# Travel awards and cover ranking · 旅行奖章与封面选取

[English](README.md) · [简体中文](README.zh-CN.md) · [Source ZIP / 源码包](Shanhe-Shiguang-v0.14.0-source.zip)

Open a file below to read its source. 选择文件展开源码。

<details>
<summary><code>m6/__init__.py</code></summary>

````python
"""Compute travel awards independently without changing photos or albums."""
````

</details>

<details>
<summary><code>m6/awards.py</code></summary>

````python
"""Read only committed M3 snapshots. Keep selections, places, times and subjects unchanged."""
from __future__ import annotations

from collections import defaultdict
from datetime import date, datetime
from hashlib import sha256
import math
import re

from .landmarks import match
from . import cover_policy, map_covers


# Match the map's stat and cityKey logic. A province entry for Taiwan cannot stand in for a city.
_DIRECT = {"北京市", "上海市", "天津市", "重庆市", "香港特别行政区", "澳门特别行政区"}
_REGIONS = (
    "北京 天津 河北 山西 内蒙古 山东",
    "辽宁 吉林 黑龙江",
    "上海 江苏 浙江 安徽 福建 江西",
    "河南 湖北 湖南",
    "广东 广西 海南",
    "重庆 四川 贵州 云南 西藏",
    "陕西 甘肃 青海 宁夏 新疆",
    "辽宁 河北 天津 山东 江苏 上海 浙江 福建 广东 广西",
    "辽宁 吉林 黑龙江 内蒙古 甘肃 新疆 西藏 云南 广西",
    "海南 台湾", "北京 天津 上海 重庆", "香港 澳门",
)
_SHORT = {full: full[:2] for full in _DIRECT}
_SHORT.update(内蒙古自治区="内蒙古", 广西壮族自治区="广西", 西藏自治区="西藏",
              宁夏回族自治区="宁夏", 新疆维吾尔自治区="新疆")
# Themes may overlap. Keep Hainan and Taiwan in applicable regional and island sets while counting 34
# regions nationally.
_PROVINCES = {s + "省": s for group in _REGIONS for s in group.split()
              if s not in _SHORT.values()}
_PROVINCES.update(_SHORT)

# Each slot has a fixed purpose. Display the place name and use the province to disambiguate it.
_SIGHTS = {
    28: ("泰山 华山 衡山 恒山 嵩山", "山东 陕西 湖南 山西 河南"),
    29: ("黄山 庐山 雁荡山", "安徽 江西 浙江"),
    30: ("五台山 峨眉山 普陀山 九华山", "山西 四川 浙江 安徽"),
    31: ("武当山 青城山 龙虎山 齐云山", "湖北 四川 江西 安徽"),
    32: ("鄱阳湖 洞庭湖 太湖 洪泽湖 巢湖", "江西 湖南 江苏/浙江 江苏 安徽"),
    33: ("瞿塘峡 巫峡 西陵峡", "重庆 重庆/湖北 湖北"),
    34: ("纳木错 羊卓雍错 玛旁雍错", "西藏 西藏 西藏"),
    35: ("北京 西安 洛阳 南京", "北京 陕西 河南 江苏"),
    36: ("平遥古城 丽江古城 阆中古城 徽州古城", "山西 云南 四川 安徽"),
    37: ("敦煌莫高窟 云冈石窟 龙门石窟 麦积山石窟", "甘肃 山西 河南 甘肃"),
    38: ("黄鹤楼 岳阳楼 滕王阁", "湖北 湖南 江西"),
    39: ("山海关 嘉峪关", "河北 甘肃"),
    40: ("武威 张掖 酒泉 敦煌", "甘肃 甘肃 甘肃 甘肃"),
    41: ("周庄 同里 甪直 西塘 乌镇 南浔", "江苏 江苏 江苏 浙江 浙江 浙江"),
}
_ALIASES = {
    "嵩山": ("嵩山少林景区", "嵩山少林寺", "少林寺塔林"),
    "瞿塘峡": ("夔门", "夔门观景台", "瞿塘关", "白帝城·瞿塘峡", "白帝城瞿塘峡"),
    "羊卓雍错": ("羊卓雍措", "羊卓雍湖", "羊卓雍错湖"),
    "玛旁雍错": ("玛旁雍措", "玛旁雍错湖"), "纳木错": ("纳木措", "纳木错湖"),
    "敦煌莫高窟": ("莫高窟",), "丽江古城": ("大研古镇", "大研古城"),
    "山海关": ("山海关长城", "山海关老龙头", "老龙头景区", "山海关天下第一关"),
    "嘉峪关": ("嘉峪关关城", "嘉峪关长城", "嘉峪关文物景区"),
    "敦煌": ("敦煌市", "敦煌莫高窟", "莫高窟", "鸣沙山月牙泉", "鸣沙山月牙泉景区"),
}
_GPS = "GPS原始定位"
_MANUAL = "用户手动确认"
_FLIGHT = re.compile(r"航拍|无人机|飞机上|机舱|舷窗|高空飞行|飞行途中|\bDJI\b|\bFC[0-9]{3,5}|drone", re.I)


def _number(x):
    return type(x) in (float, int) and math.isfinite(x)


def _period(row):
    """Accept actual capture days or confirmed months and years. A month may indicate a season but never
    an exact unlock date.

    只接受实有的拍摄日、用户确认的年月。月可判季节，不能补造解锁日。"""
    value = row.get("captureDay") or row.get("confirmedTime") or row.get("firstPhotoDay")
    if not isinstance(value, str) or not re.fullmatch(r"[0-9]{4}-(?:0[1-9]|1[0-2])(?:-[0-9]{2})?", value):
        return ""
    if value < "1900" or value > date.today().isoformat()[:len(value)]:
        return ""
    if len(value) == 10:
        try:
            date.fromisoformat(value)
        except ValueError:
            return ""
    return value


def _day(row):
    period = _period(row)
    return period if len(period) == 10 else ""


def _city(row):
    province = row["province"]
    return row.get("city") or (province if province in _DIRECT else "")


def _area_id(*names):
    # Give M6 covers a stable key across launches without storing place names.
    return sha256("\0".join(names).encode()).hexdigest()[:24]


def _rank(p):
    """Choose covers only from selected landscapes at the same location. Prefer existing quality scores
    and preferences."""
    score = p.get("score")
    quality = min(100, max(0, score)) if _number(score) else 0
    stars = p.get("rating")
    preference = (stars if type(stars) is int and 0 <= stars <= 5 else 0) * 2
    preference += 8 * bool(p.get("favorite"))
    specificity = 5 if p.get("spot") or p.get("area") or p.get("scenePlace") else 0
    light = 3 if "光影旅途" in (p.get("themes") or ()) else 0
    width, height = p.get("w"), p.get("h")
    pixels = width * height if _number(width) and _number(height) else 0
    return quality + preference + specificity + light, pixels, -p["id"]


def _badge_rank(p, landmarks):
    """Choose automatic award covers only. Treat place evidence and verified themes as read-only."""
    theme = p.get("theme")
    detail = (p.get("themeDetails") or {}).get("人文印记") or p.get("themeDetail")
    if detail in ("文博展品", "博物馆展品"):
        return None
    natural = theme in ("峰峦奇境", "山川雪峰", "江河湖海", "旷野大地")
    place = str(p.get("spot") or p.get("area") or "")
    named = (place and place not in (p.get("province"), p.get("city"))
             and re.search(r"(?:景区|长城|故宫|布达拉宫|天安门|古城|古镇|老街|大桥|广场|外滩|"
                           r"塔|关|寺|楼|大厦|山|峰|峡|湖|江|河|海|湾|瀑布|草原|沙漠)(?:观景台)?$", place))
    water = theme == "江河湖海" and p.get("scenePlace")
    # Proximity alone cannot put a flower or folk detail ahead of a local landscape.
    if theme == "草木生灵" or detail == "民俗风物":
        tier = 0
    elif p["id"] in landmarks:
        tier = 5
    elif named or water:
        tier = 4
    elif natural or detail == "古城古迹":
        tier = 3
    elif theme == "城市万象":
        tier = 2
    else:
        tier = 1
    return tier, *_rank(p)


def _distance(a, b):
    """Approximate short distances in meters for consistency checks and matching nearby shots."""
    x, y = a["gps"]
    xx, yy = b["gps"]
    return 111195 * math.hypot((x - xx) * math.cos(math.radians((y + yy) / 2)), y - yy)


def _measured(p):
    # Check display pins for rough agreement with GPS. Never derive geographic extremes from display
    # coordinates.
    # lon/lat 是图钉的显示坐标，只校验是否与 GPS 大致相容，绝不用于求极值。
    xy = p.get("gps")
    if (p.get("source") not in (_GPS, _MANUAL) or p.get("cityCenter") or p.get("linkedGPS")
            or not isinstance(xy, (list, tuple)) or len(xy) != 2 or not all(map(_number, xy))
            or not 73 < xy[0] < 136 or not 3 < xy[1] < 54
            or not _number(p.get("lon")) or not _number(p.get("lat"))
            or abs(xy[0] - p["lon"]) > .015 or abs(xy[1] - p["lat"]) > .015):
        return False
    fields = [p.get(k) or "" for k in ("device", "area", "spot", "themeDetail")]
    return not (p.get("airborne") or _FLIGHT.search(" ".join(fields + list(p.get("tags") or []))))


def _measured_ids(photos):
    points = {p["id"]: p for p in photos if _measured(p)}
    clocks = defaultdict(list)
    for pid, p in points.items():
        stamp = p.get("originalTaken", p.get("taken"))
        if not isinstance(stamp, str) or len(stamp) < 16 or not (p.get("originalTaken") or _day(p)):
            continue
        try:
            instant = datetime.fromisoformat(stamp)
        except ValueError:
            continue
        clocks[p.get("device"), instant.utcoffset()].append((instant, pid))
    outliers = set()
    for items in clocks.values():
        items.sort()
        for (a, i), (b, j), (c, k) in zip(items, items[1:], items[2:]):
            dt, du = (b - a).total_seconds(), (c - b).total_seconds()
            # Exclude flight bursts when two consecutive legs exceed rail speeds by a wide margin.
            # Drop only the middle point of an isolated jump.
            if (0 < dt <= 600 and 0 < du <= 600
                    and _distance(points[i], points[k]) > 130 * (dt + du)
                    and _distance(points[i], points[j]) > max(2000, 130 * dt)
                    and _distance(points[j], points[k]) > max(2000, 130 * du)):
                outliers.update((i, j, k))
            if (0 <= dt <= 300 and 0 <= du <= 300 and _distance(points[i], points[k]) < 1500
                    and _distance(points[i], points[j]) > max(2000, 110 * dt)
                    and _distance(points[j], points[k]) > max(2000, 110 * du)):
                outliers.add(j)
    return points.keys() - outliers


def _heights(photos):
    """Use the terrain grid only to reject implausible heights. Otherwise require nearby measurements and
    never invent an altitude.

    底图格网仅排除明显离地值。无参考时要求相邻实拍互证，绝不拿格网补海拔。"""
    accepted, uncertain = [], []
    cells = defaultdict(dict)
    for p in photos:
        alt = p.get("alt")
        if not _number(alt) or not -180 <= alt <= 8850:
            continue
        ground = p.get("ground")
        if ground is None:
            if alt > 6500:
                continue
            uncertain.append(p)
        elif _number(ground) and abs(ground - alt) <= (450 if ground > 1800 else 250):
            accepted.append(p)
        else:
            continue
        lon, lat = p["gps"]
        evidence = p.get("originalTaken", p.get("taken"))
        if evidence:
            cells[math.floor(lon * 50), math.floor(lat * 50)][lon, lat, alt, evidence] = p
    for p in uncertain:
        evidence = p.get("originalTaken", p.get("taken"))
        if not evidence:
            continue
        lon, lat = p["gps"]
        x, y = math.floor(lon * 50), math.floor(lat * 50)
        if any(abs(q["alt"] - p["alt"]) <= 90 and q.get("originalTaken", q.get("taken")) != evidence and _distance(p, q) <= 1000
               for i in range(x-1, x+2) for j in range(y-1, y+2) for q in cells[i, j].values()):
            accepted.append(p)
    return accepted


def _named(p, label, gps):
    # City and street names can contain landmark names. Accept exact names and only a small set of
    # attraction suffixes.
    names = (label, *_ALIASES.get(label, ()))
    suffixes = ("", "景区", "风景区", "风景名胜区", "旅游区", "旅游景区", "古镇", "古镇景区")
    fields = ("spot", "area", "scenePlace") if gps else ("spot", "area")
    return any(p.get(field) == name + suffix
               for field in fields if p.get(field)
               for name in names for suffix in suffixes)


def _matches(p, n, label, measured):
    if n == 35 or (n == 40 and label in ("武威", "张掖")):
        return _city(p) in (label, label + "市")
    gps = p["id"] in measured
    named = p.get("source") == _MANUAL or gps
    if n == 40:
        # Dunhuang is administered by Jiuquan. A photo known to be in Dunhuang counts only once.
        dunhuang = (_city(p) == "敦煌市" or (named and _named(p, "敦煌", gps))
                    or (gps and match("40", "敦煌", *p["gps"])))
        return dunhuang if label == "敦煌" else _city(p) == "酒泉市" and not dunhuang
    return ((named and _named(p, label, gps)) or (gps and match(str(n), label, *p["gps"])))


def _first(rows):
    # Use the earliest verifiable full capture date. Undated evidence contributes progress only.
    return min((day for row in rows if (day := _day(row))), default="")


def _complete(slots, target):
    """Count distinct criteria once each. Leave the date empty if undated evidence could change their
    order."""
    dates = [s["_day"] for s in slots if s["met"]]
    return sorted(dates)[target - 1] if len(dates) >= target and all(dates) else ""


def _medal(number, slots, *, target=None, count=None, when=None):
    target = len(slots) if target is None else target
    count = sum(s["met"] for s in slots) if count is None else count
    earned = count >= target
    if when is None:
        when = _complete(slots, target)
    return dict(number=f"{number:02}", count=min(target, count), target=target, earned=earned,
                date=when if earned else "", slots=slots)


class _Collection:
    def __init__(self, manual, covers, measured):
        self.manual = manual
        self.covers = covers
        self.made = []
        self.landmarks = set()
        self.measured = measured
        self.region_ranks = {}

    def region_rank(self, p):
        base = _badge_rank(p, self.landmarks)
        # Exempt only manually designated cover photos from exhibit restrictions. Preserve the
        # original category.
        if (base is None and p.get("coverReference") and p["province"] == "湖南省"
                and p.get("city") == "长沙市"):
            base = (4, *_rank(p))
        return cover_policy.regional_rank(
            p, base, self.landmarks, self.measured)

    def slot(self, key, label, rows, *, confirm=False, met=None, region=False):
        rows = list(rows)
        marked = confirm and key in self.manual
        photos = [p for p in rows if "id" in p]
        scenery = [p for p in photos if p["kind"] == "风景照"]
        selected = self.covers.get(key)
        if type(selected) is not int or not any(p["id"] == selected for p in scenery):
            if region:
                for p in scenery:
                    if p["id"] not in self.region_ranks:
                        self.region_ranks[p["id"]] = self.region_rank(p)
                selected = cover_policy.choose(scenery, self.region_ranks)
            elif key.startswith("r:"):
                selected = self.record_cover(photos, scenery)
            else:
                candidates = ((rank, p["id"]) for p in scenery
                              if (rank := _badge_rank(p, self.landmarks)) is not None)
                selected = max(candidates, default=(None, None))[1]
        item = dict(key=key, label=label, met=(marked or bool(rows)) if met is None else met,
                    manual=marked, canConfirm=confirm and (marked or not rows),
                    ids=[p["id"] for p in photos], cover=selected, _day=_first(rows))
        self.made.append(item)
        return item

    def regions(self, photos, snapshot):
        provinces, cities = defaultdict(list), defaultdict(list)
        # Include only confirmed visits marked for statistics. Ignore older location summaries for
        # unselected photos.
        rows = list(photos)
        for p in snapshot.get("trips", ()):
            if p.get("province") in _PROVINCES:
                rows.append(dict(province=p["province"], city=p.get("city"), captureDay=_day(p)))
        for p in rows:
            province = p["province"]
            provinces[_PROVINCES[province]].append(p)
            if city := _city(p):
                cities[province, city].append(p)
        for n, target in enumerate((1, 10, 20, 30, 34, 30, 50, 100, 200), 1):
            number = f"{n:02}"
            if n <= 5:
                slots = [self.slot(f"{number}:p:{_area_id(name)}", name, provinces[name], region=True)
                         for name in sorted(provinces)]
            else:
                slots = [self.slot(f"{number}:c:{_area_id(prov, city)}", city, cities[prov, city], region=True)
                         for prov, city in sorted(cities)]
            yield _medal(n, slots, target=target)
        for n, names in enumerate(_REGIONS, 10):
            slots = [self.slot(f"{n}:{i}", name, provinces.get(name, ()), region=True)
                     for i, name in enumerate(names.split(), 1)]
            yield _medal(n, slots)

    def record_cover(self, rows, scenery):
        """Keep the record location fixed. Automatic covers use the original or same-day nearby views.
        Other dates remain selectable."""
        if not scenery:
            return None
        original = rows[0]
        day = _day(original)
        candidates = []
        for q in scenery:
            direct = q is original
            if not direct and (not day or _day(q) != day):
                continue
            score = _badge_rank(q, self.landmarks)
            if score is None:
                continue
            w, h = q.get('w'), q.get('h')
            wide = _number(w) and _number(h) and w >= h > 0
            # Prefer landscape orientation at the same rank. Avoid repeated card images when quality
            # is comparable.
            priority = (direct and score[1] >= 68, score[0], wide, int(score[1] // 8),
                        q['id'] not in self.used_record_covers, score[1:], -_distance(q, original))
            candidates.append((priority, q['id']))
        return max(candidates, default=(None, None))[1]

    def records(self, points, heights):
        self.used_record_covers = {v for k, v in self.covers.items() if k.startswith('r:') and type(v) is int}
        for key, label, axis, choose, prefix in (
            ("east", "极东足迹", 0, max, "东经"), ("west", "极西足迹", 0, min, "东经"),
            ("south", "极南足迹", 1, min, "北纬"), ("north", "极北足迹", 1, max, "北纬"),
            ("high", "海拔之巅", None, max, ""),
        ):
            rows = heights if key == "high" else points
            if not rows:
                yield dict(key=key, label=label, pid=None, place="", date="", value="",
                           slot=self.slot("r:" + key, label, ()))
                continue
            p = choose(rows, key=lambda q: q["alt"] if axis is None else q["gps"][axis])
            nearby = [p] + [q for q in points if q["id"] != p["id"]
                            and q["province"] == p["province"] and _city(q) == _city(p)
                            and _distance(p, q) <= 250]
            value = (f"{math.floor(p['alt'])} 米" if axis is None else f"{prefix} {p['gps'][axis]:.5f}°")
            place = p.get("spot") or p.get("area") or p.get("scenePlace") or _city(p) or p["province"]
            day = _day(p)
            def role(q):
                if q is p:
                    return "纪录原照"
                if not _day(q) or not day:
                    return "时间待定"
                return "同日附近" if _day(q) == day else "其他日期"

            nearby.sort(key=lambda q: (("纪录原照", "同日附近", "其他日期", "时间待定").index(role(q)),
                                       _day(q), _distance(p, q), q["id"]))
            slot = self.slot("r:" + key, label, nearby)
            self.used_record_covers.add(slot["cover"])
            slot["info"] = [dict(id=q["id"], role=role(q), date=_period(q),
                                 distance=round(_distance(p, q))) for q in nearby]
            yield dict(key=key, label=label, pid=p["id"], place=place, date=day, value=value, slot=slot)

    def altitude(self, heights):
        top = max((p["alt"] for p in heights), default=0)
        for n, target in enumerate((3000, 4000, 5000, 5500, 6000), 22):
            chosen = [p for p in heights if p["alt"] >= target]
            rows = chosen or [p for p in heights if p["alt"] == top]
            slot = self.slot(f"{n}:alt", f"{target} 米", rows, met=bool(chosen))
            yield _medal(n, [slot], target=target, count=max(0, math.floor(top)), when=_first(chosen))

    def seasons(self, photos):
        grouped = defaultdict(lambda: [[], [], [], []])
        for p in photos:
            period = _period(p)
            if period and (city := _city(p)):
                season = int(period[5:7]) % 12 // 3
                grouped[p["province"], city][(season - 1) % 4].append(p)
        cities, dates = [], []
        for (province, city), seasons in sorted(grouped.items()):
            slots = [self.slot(f"27:s:{_area_id(province, city)}:{i}", name, rows)
                     for i, (name, rows) in enumerate(zip(("春季", "夏季", "秋季", "冬季"), seasons))]
            cities.append(dict(label=city, slots=slots))
            if all(s["met"] for s in slots):
                dates.append(_complete(slots, 4))
        cities.sort(key=lambda c: -sum(s["met"] for s in c["slots"]))
        main = cities[0]["slots"] if cities else []
        return dict(_medal(27, main, target=4, when=min(dates, default="")), cities=cities)

    def sights(self, photos, measured):
        province_photos = defaultdict(list)
        for p in photos:
            province_photos[_PROVINCES[p["province"]]].append(p)
        for n, (labels, provinces) in _SIGHTS.items():
            slots = []
            for i, (label, group) in enumerate(zip(labels.split(), provinces.split(), strict=True), 1):
                rows = [p for province in group.split("/") for p in province_photos[province]
                        if _matches(p, n, label, measured)]
                # A city match cannot establish a landmark. Reuse only specific landmarks verified
                # against the province.
                if n not in (35, 40):
                    self.landmarks.update(p["id"] for p in rows)
                slots.append(self.slot(f"{n}:{i}", label, rows, confirm=True))
            yield _medal(n, slots)


def calculate(snapshot, manual, covers):
    """Return serializable awards and records without mutating inputs or exposing file names or digests."""
    photos = [p for p in snapshot.get("photos", ()) if p.get("lightsPlace") is True
              and not p.get("locationOnly") and p.get("selected", True) and p.get("pick", True)
              and p.get("province") in _PROVINCES and p.get("kind") in ("风景照", "单人照")]
    measured = _measured_ids(photos)
    points = [p for p in photos if p["id"] in measured]
    heights = _heights(points)
    book = _Collection(manual, covers, measured)
    sights = list(book.sights(photos, measured))
    medals = [*book.regions(photos, snapshot), *book.altitude(heights),
              book.seasons(photos), *sights]
    records = list(book.records(points, heights))
    for slot in book.made:
        slot.pop("_day")
    linked = map_covers.entries(photos, medals, covers, _DIRECT, _PROVINCES, book.region_rank, _rank)
    return dict(medals=medals, records=records, mapCovers=linked)
````

</details>

<details>
<summary><code>m6/cover_policy.py</code></summary>

````python
"""Rank automatic award covers. Treat the user's choice as a starting point that a better photo can
replace."""
import json
import math
import re
import stat

from m1.reader import verify_chain
from .cover_visual import evidence


FILE = "cover_choices.json"
_HASH = re.compile("[0-9a-f]{64}")


def _unique(items):
    parsed = dict(items)
    if len(parsed) != len(items):
        raise ValueError("首图参考清单含有重复项目。")
    return parsed


def read(path):
    """Keep this list separate from pinned covers. Generate it only on confirmation, never on browsing or
    import."""
    try:
        info = verify_chain(path)
    except FileNotFoundError:
        return {}
    if not stat.S_ISREG(info.st_mode) or info.st_nlink != 1 or not 0 < info.st_size <= 8_000_000:
        raise ValueError("首图参考清单文件异常。")
    data = json.loads(path.read_text("utf8"), object_pairs_hook=_unique)
    if (not isinstance(data, dict) or data.keys() != {"version", "areas"}
            or type(data["version"]) is not int or data["version"] != 1
            or not isinstance(data["areas"], dict) or len(data["areas"]) > 34):
        raise ValueError("首图参考清单格式异常。")
    result = {}
    for province, item in data["areas"].items():
        if (not province or len(province) > 32 or not isinstance(item, dict)
                or item.keys() != {"lead", "seen"} or not isinstance(item["seen"], list)
                or not all(isinstance(v, str) and _HASH.fullmatch(v) for v in item["seen"])
                or not isinstance(item["lead"], str) or item["lead"] not in item["seen"]):
            raise ValueError("首图参考项目异常。")
        result[province] = (item["lead"], frozenset(item["seen"]))
    return result


def prepare(photos, media, index):
    """Enrich internal M6 copies only. Do not send these fields to the map, library or UI."""
    choices = read(media.parent / "m6" / FILE)
    for p in photos:
        if not p.get("lightsPlace") or p.get("kind") != "风景照":
            continue
        digest = index[p["id"]][0]
        lead, seen = choices.get(p["province"], (None, ()))
        p["coverReference"] = digest == lead
        p["coverReviewed"] = digest in seen
        if digest == lead or digest not in seen:
            p["coverVisual"] = evidence(media, digest, p)
        elif p.get("city") and (p.get("theme") in ("城市万象", "江河湖海")
                                or p.get("themeDetail") in ("文博展品", "博物馆展品")):
            # Use older candidates to add visual cues for city covers only. Preserve award selections.
            p["mapVisual"] = evidence(media, digest, p)


def _santan(p, measured, names):
    # Use the southern viewpoint of Three Pools Mirroring the Moon only to assess cover relevance,
    # never for location or progress.
    if p.get("province") != "浙江省" or p.get("city") not in ("杭州市", "杭州"):
        return False
    if p.get("theme") not in ("江河湖海", "人文印记", "城市万象", "光影旅途"):
        return False
    if names & {"三潭印月", "三潭映月", "小瀛洲", "西湖三潭印月", "三潭印月景区", "三潭印月岛"}:
        return True
    if p["id"] not in measured or p.get("theme") != "江河湖海" or not p.get("gps"):
        return False
    lon, lat = p["gps"]
    return math.hypot((lon - 120.13972) * 96200, (lat - 30.23944) * 111195) <= 165


def _local_interest(p, measured, landmarks, tier):
    theme = p.get("theme")
    detail = p.get("themeDetail")
    tags = set(p.get("tags") or ())
    v = p.get("coverVisual", {})
    names = set()
    if p["id"] in measured or p.get("source") == "用户手动确认":
        names = {p.get(k) for k in ("spot", "area", "scenePlace") if p.get(k)}
    if theme == "草木生灵" or detail == "民俗风物":
        return 0
    if _santan(p, measured, names):
        return 6
    if "广州塔" in names and v.get("tower") != 1:
        # A precise fix on top of a tower does not mean the tower appears in the shot.
        return 2
    if theme == "城市万象" and v.get("nightWater"):
        if p.get("province") == "重庆市":
            return 6 if names & {"重庆来福士", "重庆来福士广场", "来福士广场", "朝天门", "洪崖洞"} else 5
        return max(tier, 4)
    if theme == "江河湖海" and v.get("lakePanorama"):
        if p.get("province") == "新疆维吾尔自治区" and "赛里木湖" in names:
            return 6
        return max(tier, 5 if "雪山冰川" in tags else 4)
    if p["id"] in landmarks:
        return 5
    if not names and tier == 4:
        tier = 3  # Address text alone cannot add landmark points when location evidence is weak.
    if detail == "古城古迹" and names & {"故宫博物院", "布达拉宫", "黄鹤楼", "乐山大佛", "嘉峪关关城"}:
        return 5
    if theme == "城市万象" and names & {"东方明珠", "东方明珠广播电视塔", "天津之眼", "广州塔", "外滩"}:
        return 5
    if ({"山川峡谷", "湖泊河流"} <= tags or {"花海田园", "湖泊河流"} <= tags
            or {"海洋海岸", "城市风光"} <= tags or {"彩虹", "海洋海岸"} <= tags):
        return max(4, tier)
    return tier


def regional_rank(p, base, landmarks, measured):
    """Return local relevance, image quality, resolution and a stable tie-breaker."""
    if base is None:
        return None
    tier, quality, pixels, tie = base
    tier = _local_interest(p, measured, landmarks, tier)
    visual = p.get("coverVisual", {})
    fit = visual.get("quality", 0)
    if fit <= -6:
        tier = -1
    elif p.get("theme") == "城市万象" and visual.get("nightWater"):
        quality += 3
    elif p.get("theme") == "江河湖海" and visual.get("lakePanorama"):
        quality += 3
    return tier, quality + fit, pixels, tie


def choose(rows, ranks):
    """Compare all new candidates each time so dates, arrival order or a random draw cannot rotate
    covers."""
    lead = next((p for p in rows if p.get("coverReference")), None)
    if lead is None or ranks[lead["id"]] is None:
        return max((p["id"] for p in rows if ranks[p["id"]] is not None),
                   key=ranks.get, default=None)
    best = lead["id"]
    reference = ranks[best]
    tier, quality = reference[:2]
    # A manually chosen representative view should not lose points because its metadata lacks a
    # landmark name.
    tier = max(4, tier)
    upgrades = []
    for p in rows:
        if p.get("coverReviewed") or p is lead:
            continue
        rank = ranks[p["id"]]
        if rank is None or rank[0] < tier or rank[1] < 70:
            continue
        # Allow a small quality gap for a more distinctive landmark. Within one tier require visible
        # improvement.
        # 更具代表性的地标允许少量画质差距，同级须有清晰可见的提升。
        if rank[1] >= quality + (6 if rank[0] == tier else -18):
            upgrades.append(p["id"])
    return max(upgrades, key=ranks.get, default=best)
````

</details>

<details>
<summary><code>m6/cover_visual.py</code></summary>

````python
"""Rank award and map covers from thumbnails only. Do not load originals, topic caches or models."""
from functools import lru_cache
from io import BytesIO
from pathlib import Path
import re
import stat

from PIL import Image, ImageChops, ImageFilter

from m1.reader import verify_chain


def _vertical(gray):
    """Find narrow contours with consistent contrast across rows. This is a hint and cannot identify a
    building."""
    # Look for a light or dark tower row by row. Allow changes in width but require a stable axis in
    # most rows.
    frame = gray.resize((36, 24), Image.Resampling.BILINEAR).tobytes()
    for x in range(7, 29):
        light = dark = 0
        for y in range(2, 21):
            i = 36 * y + x
            center = frame[i]
            for d in (3, 6, 7):
                left, right = center - frame[i-d], center - frame[i+d]
                if left > 32 and right > 32:
                    light += 1
                    break
                if left < -32 and right < -32:
                    dark += 1
                    break
        if max(light, dark) >= 12:
            return 1
    return -1


def _waterscape(rgb):
    """Assess wide framing. Callers independently verify the location and theme."""
    if rgb.width < 1.12 * rgb.height:
        return None
    frame = rgb.resize((48, 32), Image.Resampling.BILINEAR)
    levels = frame.convert("L").tobytes()
    colors = frame.load()
    if sum(levels[:48*7]) < 48*7*108:
        # Require lights across the skyline, tall illuminated buildings and broken reflections below
        # for night scenes.
        skyline = high = reflected = 0
        for x in range(48):
            lit = [y for y in range(6, 25) if max(colors[x, y]) >= 108]
            if not lit:
                continue
            skyline += 1
            high += lit[0] < 18 and len(lit) >= 3
            strip = levels[24*48+x::48]
            bright = max(strip)
            reflected += (bright - min(strip) >= 15 and
                          any(max(colors[x, y]) >= 58 and
                              max(colors[x, y]) - min(colors[x, y]) >= 13 for y in range(24, 32)))
        if skyline >= 12 and high >= 4 and reflected >= 5:
            return "nightWater"
    # Look for broad blue water below the middle and a continuous uneven band of contrast above the
    # shore.
    # Exclude plain blue skies, level dividing lines and foregrounds that fill the lower frame.
    def blue(x, y):
        r, g, b = colors[x, y]
        return b >= 76 and b > r+18 and b >= g-3
    if sum(blue(x, y) for x in range(48) for y in (21, 24, 27, 30)) < 144:
        return None
    ridge = []
    for x in range(48):
        column = levels[x::48]
        steps = [y for y in range(9, 23) if abs(column[y+1] - column[y-1]) >= 18]
        if steps and max(column[8:23]) - min(column[8:23]) >= 34:
            ridge.append(steps[0])
    if len(ridge) >= 25 and len(set(ridge)) >= 3:
        return "lakePanorama"
    return None


def _brocade(rgb):
    """Look for dense interleaved pale marks on horizontal blue bands near the thumbnail center. Compare
    exhibits within a city only."""
    frame = rgb.resize((64, 48), Image.Resampling.BILINEAR)
    pixels = frame.load()
    rows = []
    for y in range(48):
        blue = 0
        changes = 0
        prev = False
        for x in range(4, 60):
            r, g, b = pixels[x, y]
            colored = b > r + 18 and b > g + 10 and b > 60
            blue += colored
            changes += colored != prev
            prev = colored
        if blue >= 9 and changes >= 7:
            rows.append(y)
    return (6 <= len(rows) <= 31 and rows[-1] - rows[0] <= 33
            and 14 <= sum(rows) / len(rows) <= 34)


@lru_cache(maxsize=2048)
def _measure(path, size, modified, inode, angle, check_tower, textile):
    # Cache scores and scene cues only. Discard pixel data.
    with path.open("rb") as file:
        raw = file.read(size + 1)
    if len(raw) != size:
        raise ValueError()
    with Image.open(BytesIO(raw), formats=["JPEG"]) as thumb:
        if max(thumb.size) > 312 or min(thumb.size) < 16:
            raise ValueError()
        rgb = thumb.convert("RGB")
    if angle:
        rgb = rgb.rotate(-angle, expand=True)
    gray = rgb.convert("L")
    small = gray.resize((96, 64), Image.Resampling.BILINEAR)
    hist = small.histogram()
    total = 96 * 64
    if max(sum(hist[:10]), sum(hist[246:])) > total * .985:
        return -8, -1, None
    scene = "brocade" if textile and _brocade(rgb) else _waterscape(rgb)
    # Local contrast preserves clear skies, snow and night views better than overall brightness.
    edges = ImageChops.difference(small, small.filter(ImageFilter.BoxBlur(1)))
    sharp = sum(edges.histogram()[9:])
    if sharp < 6 and not scene:
        return -7, -1, None
    quality = 2 if sharp > 300 else 0 if sharp > 60 else -2
    # Center-crop cards horizontally. Portraits and wide panoramas lose more of their framing.
    aspect = gray.width / gray.height
    quality += 2 if 1.2 <= aspect <= 2.2 else -2 if aspect < .85 or aspect > 3 else 0
    middle = sum(edges.crop((12, 14, 84, 50)).histogram()[9:])
    if middle > sharp * .45:
        quality += 2
    elif middle < sharp * .14:
        quality -= 1
    return quality, _vertical(gray) if check_tower else 0, scene


def evidence(media, digest, p):
    """Return a quality adjustment and tall-subject cues. Fall back to existing scores if the image
    cannot be read."""
    if (p.get("kind") != "风景照" or not isinstance(digest, str)
            or not re.fullmatch("[a-f0-9]{64}", digest)):
        return dict(quality=0, tower=0)
    angle = p.get("rotation", 0)
    if type(angle) is not int or angle not in (0, 90, 180, 270):
        angle = 0
    tower = p.get("theme") in ("城市万象", "人文印记") or any(
        isinstance(p.get(k), str) and "塔" in p[k] for k in ("spot", "area", "scenePlace"))
    try:
        path = Path(media).absolute() / "thumbs" / (digest + ".jpg")
        info = verify_chain(path)
        if (not stat.S_ISREG(info.st_mode) or info.st_nlink != 1
                or not 0 < info.st_size <= 512_000):
            raise ValueError()
        textile = p.get("city") == "乌鲁木齐市" and p.get("province") == "新疆维吾尔自治区"
        quality, vertical, scene = _measure(
            path, info.st_size, info.st_mtime_ns, info.st_ino, angle, tower, textile)
        result = dict(quality=quality, tower=vertical)
        if scene:
            result[scene] = True
        return result
    except (OSError, ValueError, SyntaxError, Image.DecompressionBombError):
        return dict(quality=0, tower=0)
````

</details>

<details>
<summary><code>m6/display.py</code></summary>

````python
"""Serve only built-in award artwork. User photos never pass through this interface."""
import base64
from functools import lru_cache
from io import BytesIO
import json
from pathlib import Path
import re

HERE = Path(__file__).resolve().parent / 'medals'
ASSETS = ('index.html','gallery.css','collection.css','catalog.js','collection.js',
          'reverse.js','metal.js','gallery.js','layout.json')
SHEETS = ('peaks','passes','seasons','towns','lakes','northern',*(f'plate{i}' for i in range(1,10)))


def embed(ui, nonce):
    folder = ui.parents[1] / 'm6' / 'medals'
    def read(name):
        return (folder / name).read_text(encoding='utf8')
    child = read('index.html')
    child = re.sub(r'<meta http-equiv="Content-Security-Policy".*?>','', child)
    child = child.replace('<link rel="stylesheet" href="gallery.css">',
                          '<style>'+read('gallery.css')+read('collection.css')+(ui.parents[1]/'review_ui/theme.css').read_text(encoding='utf8')+'</style>')
    child = child.replace('<script src="art.js"></script>',
                          '<script src="catalog.js"></script><script src="collection.js"></script>')
    child = re.sub(r'<script src="([a-z]+\.js)"></script>',
                   lambda m: f'<script nonce="{nonce}">'+read(m[1])+'</script>', child)
    safe = json.dumps(child,ensure_ascii=False).replace('<', r'\u003c')
    return ('<style>'+(ui/'medals.css').read_text('utf8')+'</style>'
            +f'<script nonce="{nonce}">window.medalDocument='+safe+';\n'
            +(ui/'medals.js').read_text('utf8')+'</script>')


@lru_cache(maxsize=1)
def layout():
    return json.loads((HERE / 'layout.json').read_text('utf8'))


@lru_cache(maxsize=3)
def _sheet(key):
    from PIL import Image
    if key not in SHEETS:
        raise ValueError()
    path = HERE / 'art' / (key+'.png')
    if path.resolve() != path or path.stat().st_size > 8_000_000:
        raise ValueError()
    with Image.open(path,formats=['PNG']) as im:
        if max(im.size) > 4096:
            raise ValueError()
        return im.convert('RGB')


@lru_cache(maxsize=46)
def _render(number, small):
    # Crop along design edges, render thumbnails or individual textures on demand, and discard PNG
    # metadata.
    key, x, y, right, bottom = layout()[number]
    img = _sheet(key).crop((x,y,right,bottom))
    if small:
        from PIL import Image
        img.thumbnail((320,320),Image.Resampling.LANCZOS)
    out = BytesIO()
    img.save(out,format='JPEG',quality=91 if small else 97,subsampling=0)
    return 'data:image/jpeg;base64,'+base64.b64encode(out.getvalue()).decode('ascii')


def artwork(payload):
    n = payload.get('number')
    small = payload.get('small',False)
    if type(n) is not str or n not in layout() or type(small) is not bool:
        return dict(ok=False,error='请核对奖章编号。')
    return dict(ok=True,image=_render(n,small))
````

</details>

<details>
<summary><code>m6/landmarks.py</code></summary>

````python
"""Selected public landmark points for M6. See LANDMARKS.md for sources, coordinate assumptions and
coverage limits."""
from math import asin, cos, radians, sin, sqrt


# Map (award ID, name) to (longitude, latitude, radius in meters). Cities and lakes use separate
# criteria.
_POINTS = {
    ("28", "泰山"): ((117.10750, 36.25583, 450),),
    ("28", "华山"): ((110.08083, 34.46333, 500),),
    ("28", "衡山"): ((112.68472, 27.30167, 400),),
    ("28", "恒山"): ((113.72596, 39.67169, 350),),
    ("28", "嵩山"): ((112.96028, 34.48472, 350), (112.938611, 34.505278, 75), (112.935396, 34.508141, 130)),
    ("29", "黄山"): ((118.168889, 30.141111, 500),),
    ("29", "庐山"): ((115.9934, 29.5594, 350), (115.973333, 29.57250, 280)),
    ("29", "雁荡山"): ((121.08309, 28.36560, 160),),
    ("30", "五台山"): ((113.589861, 39.009039, 200), (113.589438, 39.007661, 160)),
    ("30", "峨眉山"): ((103.336802, 29.52567, 300), (103.434111, 29.56345, 100)),
    ("30", "普陀山"): ((122.3864, 30.0108, 350),),
    ("30", "九华山"): ((117.80444, 30.48222, 400), (117.804255, 30.491865, 160)),
    ("31", "武当山"): ((111.00389, 32.40083, 350),),
    ("31", "青城山"): ((103.557783, 30.910499, 300),),
    ("31", "龙虎山"): ((116.95833, 28.11361, 250),),
    ("31", "齐云山"): ((118.03250, 29.80833, 300),),
    # The Kuimen viewpoint lies upstream. Check Baidi City and the gorge separately to exclude
    # surrounding roads.
    ("33", "瞿塘峡"): (
        (109.56167, 31.04306, 220), (109.57054111, 31.04349, 250), (109.57922, 31.03882, 220),
    ),
    ("33", "巫峡"): ((110.08333, 31.02500, 200),),
    ("33", "西陵峡"): ((111.26052, 30.76728, 130),),
    ("36", "平遥古城"): ((112.15444, 37.20139, 340),),
    ("36", "丽江古城"): ((100.22694, 26.87972, 200),),
    ("36", "阆中古城"): ((105.96424, 31.57886, 160), (105.96904, 31.57398, 100)),
    ("36", "徽州古城"): ((118.43056, 29.867639, 150),),
    ("37", "敦煌莫高窟"): ((94.80500, 40.03806, 180),),
    ("37", "云冈石窟"): ((113.12250, 40.11000, 220),),
    ("37", "龙门石窟"): ((112.47111, 34.55444, 220),),
    ("37", "麦积山石窟"): ((106.005973, 34.350136, 140),),
    ("38", "黄鹤楼"): ((114.29694, 30.54694, 110),),
    ("38", "岳阳楼"): ((113.088339, 29.384731, 95),),
    ("38", "滕王阁"): ((115.87580, 28.68410, 110),),
    ("39", "山海关"): ((119.75248, 40.00830, 100), (119.754144, 40.009364, 95)),
    ("39", "嘉峪关"): ((98.216164, 39.801396, 190),),
    ("40", "敦煌"): (
        (94.66389, 40.14111, 1500), (94.80500, 40.03806, 180), (94.66944, 40.08744, 300),
    ),
    ("41", "周庄"): ((120.84556, 31.11472, 170),),
    ("41", "同里"): ((120.716123, 31.159829, 150),),
    ("41", "甪直"): ((120.878178, 31.275428, 150),),
    ("41", "西塘"): ((120.88889, 30.94722, 160),),
    ("41", "乌镇"): ((120.48343, 30.75247, 130),),
    ("41", "南浔"): ((120.423120, 30.871970, 140),),
}


def match(number: str, label: str, lon: float, lat: float) -> bool:
    """Accept only verified original GPS from selected photos. Compute the spatial match only."""
    if not isinstance(number, str) or not isinstance(label, str):
        return False
    if type(lon) not in (float, int) or type(lat) not in (float, int):
        return False
    if not (73 <= lon <= 136 and 3 <= lat <= 54):
        return False
    for x, y, radius in _POINTS.get((number, label), ()):
        # Filter with a box widened for China's northernmost latitude before computing spherical
        # distance.
        if abs(lon - x) * 60_000 > radius or abs(lat - y) * 110_000 > radius:
            continue
        hav = (sin(radians(lat - y) / 2) ** 2
               + cos(radians(lat)) * cos(radians(y)) * sin(radians(lon - x) / 2) ** 2)
        if 2 * 6_371_008.8 * asin(sqrt(hav)) <= radius:
            return True
    return False
````

</details>

<details>
<summary><code>m6/map_covers.py</code></summary>

````python
"""Choose temporary covers for map pins and city cards. Return only photo IDs from the current snapshot."""
from collections import defaultdict
import math
import re

from . import cover_policy


def _year(p):
    raw = p.get("captureDay") or p.get("confirmedTime")
    if not raw and "captureDay" not in p:
        raw = (p.get("taken") or "")[:10]
    return raw[:4] if isinstance(raw, str) and re.match(r"^[0-9]{4}", raw) else "时间未知"


def _framing(p):
    w, h = p.get("w"), p.get("h")
    if not all(type(x) in (int, float) and x > 0 and math.isfinite(x) for x in (w, h)):
        return 0
    ratio = h/w if p.get("rotation") in (90, 270) else w/h
    return round(6 * min(ratio, 1/ratio))


def _exhibit(p, quality):
    # Do not write names to photos or infer a particular exhibit from a museum location.
    visual = p.get("mapVisual") or p.get("coverVisual") or {}
    text = " ".join(str(p.get(k) or "") for k in ("note", "spot", "scenePlace"))
    named = any(word in text for word in ("镇馆之宝", "镇馆文物", "国宝级文物", "国家一级文物"))
    priority = 2 if named else 0
    if p["province"] == "新疆维吾尔自治区" and p.get("city") == "乌鲁木齐市":
        if "五星出东方利中国" in text:
            priority = 4
        elif visual.get("brocade"):
            priority = 3
        elif "伏羲女娲" in text:
            priority = max(1, priority)
    fit = visual.get("quality", 0)
    score, pixels, tie = quality(p)
    return fit > -6, priority, score + fit + _framing(p), pixels, tie


def entries(photos, medals, covers, direct, labels, region_rank, quality):
    """Reuse award covers at province level. Rank cities and years separately, keeping candidates within
    scope.

    全省沿用奖章首图。按市、年份独立比较，绝不从范围外借图。"""
    groups = defaultdict(list)
    for p in photos:
        if p["kind"] != "风景照":
            continue
        province, city = p["province"], p.get("city")
        for year in ("", _year(p)):
            groups[province, "", year].append(p)
            if city and city != province and province not in direct:
                groups[province, city, year].append(p)

    # When multiple awards refer to a province, prefer manual choices and break ties by award ID.
    province_heads = {}
    for medal in medals[:21]:
        if "06" <= medal["number"] <= "09":
            continue
        for slot in medal["slots"]:
            pid = slot["cover"]
            if pid is not None:
                pinned = covers.get(slot["key"]) == pid
                old = province_heads.get(slot["label"])
                if old is None or pinned and not old[0]:
                    province_heads[slot["label"]] = pinned, pid

    ranks = {}
    for p in photos:
        if p["kind"] != "风景照":
            continue
        row = dict(p, coverVisual=p["mapVisual"]) if "mapVisual" in p else p
        rank = region_rank(row)
        if rank is not None:
            tier, score, pixels, tie = rank
            rank = tier, score + _framing(p), pixels, tie
        ranks[p["id"]] = rank

    out = []
    for (province, city, year), rows in groups.items():
        head = None
        if not city:
            head = province_heads.get(labels[province], (False, None))[1]
            if head is not None and not any(p["id"] == head for p in rows):
                head = None
        if head is None:
            head = cover_policy.choose(rows, ranks)
        # Consider exhibits only when no other landscape candidate is available in the city and range.
        if head is None and (city or province in direct):
            head = max(rows, key=lambda p: _exhibit(p, quality))["id"]
        if head is not None:
            out.append(dict(province=province, city=city, year=year, cover=head))
    return out
````

</details>

<details>
<summary><code>m6/service.py</code></summary>

````python
"""Compute awards and manual records from committed map snapshots and read-only capture metadata."""
from contextlib import closing
import json
import math
import os
from pathlib import Path
import re
import sqlite3
import stat
import tempfile

from m1.reader import verify_chain
from m3.backend import read_db, PICKS, china, HEX
from m3.terrain_context import _grid, _cell, _WIDTH, _HEIGHT
from .awards import calculate
from . import cover_policy

SLOT = re.compile('[a-z0-9:-]{1,80}')
class SnapshotChanged(ValueError):
    pass


FLIGHT = re.compile(r'DJI|drone|quadcopter|无人机|航拍|\bFC\d{3,}|MAVIC|PHANTOM|AUTEL', re.I)


def _focus(point):
    return (isinstance(point, list) and len(point) == 2
            and all(type(n) is int and 0 <= n <= 100 for n in point))


def _state(path):
    try:
        st = verify_chain(path)
    except FileNotFoundError:
        return {'version': 1, 'manual': [], 'covers': {}}
    if not stat.S_ISREG(st.st_mode) or st.st_nlink != 1 or st.st_size > 2_000_000:
        raise ValueError()
    data = json.loads(path.read_text('utf8'))
    if (not isinstance(data, dict) or data.keys() - {'recordFocus'} != {'version','manual','covers'}
            or not isinstance(data.get('recordFocus', {}), dict)
            or any(not re.fullmatch(r'r:(?:east|west|north|south|high)', key) or not _focus(point)
                   for key, point in data.get('recordFocus', {}).items())
            or type(data['version']) is not int or data['version'] != 1 or not isinstance(data['manual'], list)
            or not isinstance(data['covers'], dict)
            or any(not isinstance(k, str) or not SLOT.fullmatch(k)
                   for k in [*data['manual'], *data['covers']])
            or any(not isinstance(h, str) or not HEX.fullmatch(h) for h in data['covers'].values())):
        raise ValueError()
    return data


def _save(path, data):
    raw = json.dumps(data, ensure_ascii=False, sort_keys=True).encode()
    if len(raw) > 2_000_000:
        raise ValueError()
    verify_chain(path.parent.parent)
    path.parent.mkdir(exist_ok=True)
    verify_chain(path.parent)
    fd, tmp = tempfile.mkstemp(dir=path.parent)
    try:
        with os.fdopen(fd, 'wb') as stream:
            stream.write(raw)
            stream.flush()
            os.fsync(stream.fileno())
        os.replace(tmp, path)
    finally:
        Path(tmp).unlink(missing_ok=True)


def _ground(grid, lon, lat):
    # Use terrain only to exclude airborne or implausible readings. Never substitute it for measured
    # altitude.
    x, y = _cell(lon, lat)
    if grid and 0 <= x < _WIDTH and 0 <= y < _HEIGHT:
        return grid[y * _WIDTH + x] * 32 or None
    return None


def snapshot_copy(backend):
    snapshot = backend.last
    rows = {}
    if backend.m1.is_file():
        with closing(read_db(backend.m1)) as db:
            kinds = {}
            for digest, raw, kind in db.execute('SELECT hash,meta,kind FROM library WHERE ' + PICKS):
                if digest in backend.hidden:
                    continue
                kinds[digest] = kind
                try:
                    meta = json.loads(raw)
                except (ValueError, TypeError):
                    continue
                if isinstance(meta, dict):
                    rows[digest] = meta
            if kinds != {backend.index[p['id']][0]:p['kind'] for p in snapshot['photos']}:
                raise SnapshotChanged()
    grid = _grid(backend.terrain_root) if rows else None
    photos = []
    for original in snapshot['photos']:
        p = dict(original)
        photos.append(p)
        meta = rows.get(backend.index[p['id']][0], {})
        gps = meta.get('gps')
        p['airborne'] = bool(FLIGHT.search(str(meta.get('make',''))+' '+str(meta.get('model',''))))
        p.update(alt=None, gps=None, ground=None)
        if (not isinstance(gps, list) or len(gps) != 2 or not china(*gps)
                or p.get('cityCenter') or meta.get('linkedGPS') or p.get('linkedGPS')
                or not china(p.get('lon'), p.get('lat'))):
            continue
        # M3 adjusts coordinates for display. User-corrected locations cannot establish capture
        # records.
        import geo
        lon, lat = gps
        options = [(lon,lat), geo._display_point(lon,lat)]
        if not any(abs(x-p['lon']) < 1e-5 and abs(y-p['lat']) < 1e-5 for x,y in options):
            continue
        p['gps'] = gps
        alt = meta.get('alt')
        if type(alt) in (int,float) and math.isfinite(alt):
            p.update(alt=alt, ground=_ground(grid,lon,lat))
    return dict(snapshot, photos=photos)


def slots(result):
    for medal in result['medals']:
        yield from medal['slots']
        for city in medal.get('cities', []):
            yield from city['slots']
    for record in result['records']:
        if record.get('slot'):
            yield record['slot']


class Collection:
    def __init__(self, backend):
        self.backend = backend
        self.last_revision = None
        self.earned = None
        self.cache = None

    def call(self, action, payload):
        try:
            with self.backend.lock:
                return self._call(action, payload)
        except SnapshotChanged:
            return dict(ok=False, stale=True, error='照片库已更新，请刷新地图。')
        except (OSError, TypeError, ValueError, KeyError, RecursionError, sqlite3.Error):
            return dict(ok=False, error='印记资料暂不可用，请检查本机数据。已保留原记录。')

    def _call(self, action, payload):
        b = self.backend
        if (not b.last or type(payload.get('revision')) is not int
                or payload['revision'] != b.revision or b.hidden_photos() != b.hidden):
            return dict(ok=False, stale=True, error='地图记录已更新，请刷新后重试。')
        if action == 'awards' and self.last_revision == b.revision and self.cache:
            return self.cache
        path = b.media.parent / 'm6' / 'collection.json'
        state = _state(path)
        # Shandong moved to the northern collection. Apply the move on manual save and leave read-only
        # views untouched.
        covers = state['covers']
        if '12:7' in covers:
            covers.setdefault('10:6', covers.pop('12:7'))
        manual = set(state['manual'])
        by_hash = {digest:pid for pid,(digest,_) in b.index.items()}
        snapshot = snapshot_copy(b)
        cover_policy.prepare(snapshot["photos"], b.media, b.index)
        photos = {p['id']:p for p in snapshot['photos']}

        def compute():
            covers = {k:by_hash[h] for k,h in state['covers'].items() if h in by_hash}
            return calculate(snapshot, manual, covers)

        result = compute()
        if action != 'awards':
            key = payload['key']
            if not isinstance(key,str) or not SLOT.fullmatch(key):
                raise ValueError()
            slot = {s['key']:s for s in slots(result)}[key]
            if action == 'awardConfirm' and type(payload.get('visited')) is bool:
                if not slot['canConfirm'] and key not in manual:
                    raise ValueError()
                if payload['visited']:
                    manual.add(key)
                else:
                    manual.discard(key)
                state['manual'] = sorted(manual)
            elif action == 'awardCover':
                pid = payload['id']
                if key.startswith('r:'):
                    point = payload.get('focus')
                    if point is not None and (not _focus(point) or pid is None):
                        raise ValueError()
                    if point and point != [50, 50]:
                        state.setdefault('recordFocus', {})[key] = point
                    elif 'recordFocus' in state:
                        state['recordFocus'].pop(key, None)
                        if not state['recordFocus']:
                            del state['recordFocus']
                if pid is None:
                    state['covers'].pop(key,None)
                elif (type(pid) is int and pid in slot['ids'] and photos[pid]['kind']=='风景照'):
                    state['covers'][key] = b.index[pid][0]
                else:
                    raise ValueError()
            else:
                raise ValueError()
            result = compute()
            _save(path, state)
        for item in slots(result):
            item['pinned'] = (item.get('cover') is not None and
                              by_hash.get(state['covers'].get(item['key'])) == item['cover'])
            if item['pinned'] and item['key'] in state.get('recordFocus', {}):
                item['focus'] = state['recordFocus'][item['key']]
        current = {m['number'] for m in result['medals'] if m['earned']}
        newly = sorted(current - self.earned) if self.earned is not None else []
        self.earned = current
        self.last_revision = b.revision
        self.cache = dict(result,ok=True,revision=b.revision,newly=[], photos=[
            {'id':p['id'], 'kind':p['kind']} for p in photos.values()])
        return dict(self.cache, newly=newly)
````

</details>
