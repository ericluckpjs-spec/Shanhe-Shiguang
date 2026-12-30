# Medal gallery · 奖章图册

[English](README.md) · [简体中文](README.zh-CN.md) · [Source ZIP / 源码包](Shanhe-Shiguang-v0.14.0-source.zip)

Open a file below to read its source. 选择文件展开源码。

<details>
<summary><code>m6/medals/catalog.js</code></summary>

````javascript
// Medal inscriptions and catalog text. IDs match computed achievements. The catalog stores no visits.
window.medalCatalog = [
    {
        number:'01', title:'初见山河', group:'九州足迹',
        verse:['晨光开一径','山色入新笺'],
        text:'一张山水长卷，起笔处只需一点。它可以是故乡的河湾，也可以是远行途中遇见的第一道山梁。',
        rule:'点亮首个省级行政区'
    },
    {
        number:'02', title:'行走十省', group:'九州足迹',
        verse:['十方风土异','一路听乡音'],
        text:'翻过一道山，村里的屋顶换了式样。渡过一条河，街上的口音也变了。十地风物，藏在这些细微处。',
        rule:'累计点亮 10 个省级行政区'
    },
    {
        number:'03', title:'纵横神州', group:'九州足迹',
        verse:['山作纵横笔','江分浓淡墨'],
        text:'大江从群山间向东流，南北往来的路与河道交错。一段沿江，一段越岭，渐渐织出神州的经纬。',
        rule:'累计点亮 20 个省级行政区'
    },
    {
        number:'04', title:'大美中国', group:'九州足迹',
        verse:['风吹千里麦','雨润万重青'],
        text:'同一个春天，南方水田里已插下新秧，北方的山口还留着积雪。幅员之广，从一季之中就能看见。',
        rule:'累计点亮 30 个省级行政区'
    },
    {
        number:'05', title:'山河无缺', group:'九州足迹',
        verse:['四海收圆镜','千山合一章'],
        text:'从雪线到海岸，从草原到岛屿，三十四处省级足迹合成一幅全景。沿着长卷细看，每一处仍有小路通向远方。',
        rule:'点亮全部 34 个省级行政区'
    },
    {
        number:'06', title:'三十城记', group:'九州足迹',
        verse:['三十城门月','各悬一盏灯'],
        text:'初到一城，最容易记住一座桥、一扇门，或傍晚最先亮灯的那条街。三十座城，各有自己的开场。',
        rule:'累计点亮 30 座城市'
    },
    {
        number:'07', title:'五十城记', group:'九州足迹',
        verse:['路随山势转','巷傍水声长'],
        text:'山城的路沿坡而上，水城的巷沿河而生。五十座城，街巷的走向透露着脚下的地貌。',
        rule:'累计点亮 50 座城市'
    },
    {
        number:'08', title:'百城足迹', group:'九州足迹',
        verse:['百城灯次第','一水映高低'],
        text:'古塔、钟楼、成排的屋脊与玻璃幕墙，在暮色里留下不同的轮廓。百城相聚，像一幅连绵的天际线。',
        rule:'累计点亮 100 座城市'
    },
    {
        number:'09', title:'千里百城', group:'九州足迹',
        verse:['千里连车辙','百城传晚钟'],
        text:'驿道、渡口和车站，曾把相隔千里的城镇接在一起。两百座城散落在路网间，各自迎来清晨的第一班车。',
        rule:'累计点亮 200 座城市'
    },
    {
        number:'10', title:'北地山河', group:'九州足迹',
        verse:['长城连塞北','旭日上岱宗'],
        text:'长城沿燕山和太行山起伏，越过关隘，远接草原。黄河在晋陕峡谷间奔流，入鲁后舒展开来。朝阳越过泰山，照亮山脚下的平原。',
        rule:'点亮北京、天津、河北、山西、内蒙古、山东'
    },
    {
        number:'11', title:'白山黑水', group:'九州足迹',
        verse:['松梢擎夜雪','江上走春冰'],
        text:'从长白山的雪林到黑龙江畔，鹿蹄在新雪上留下细小的印记。春暖时江冰开裂，冰排顺流而下，黑土地又迎来播种的时节。',
        rule:'点亮辽宁、吉林、黑龙江'
    },
    {
        number:'12', title:'江南拾光', group:'九州足迹',
        verse:['檐雨穿深巷','潮声到远帆'],
        text:'沿着水巷走过一座石桥，柳影落在河埠的青石上。远处白帆拐过塔影，细雨从粉墙黛瓦间飘来。',
        rule:'点亮上海、江苏、浙江、安徽、福建、江西'
    },
    {
        number:'13', title:'中原寻迹', group:'九州足迹',
        verse:['河洛埋青璧','荆湘起白帆'],
        text:'黄河与洛河交汇的地方，古都遗址层层相叠。越过伏牛山南行，长江两岸又展开荆楚的湖泽与平畴。',
        rule:'点亮河南、湖北、湖南'
    },
    {
        number:'14', title:'岭南风韵', group:'九州足迹',
        verse:['榕阴连骑楼','海雨过花市'],
        text:'骑楼下的长廊给行人留出一片阴凉。榕树的气根、满街的花木和午后骤来的雨，都是南方街头的风景。',
        rule:'点亮广东、广西、海南'
    },
    {
        number:'15', title:'西南秘境', group:'九州足迹',
        verse:['江回千嶂里','田叠半山间'],
        text:'横断山间，几条大江在深谷里并肩南下。湿润的山坡上，梯田顺等高线铺开，一层层盛住天光。',
        rule:'点亮西南全部 5 个省级行政区'
    },
    {
        number:'16', title:'西北长歌', group:'九州足迹',
        verse:['驼铃摇大漠','雪水养新绿'],
        text:'雪山的融水奔向山麓，在戈壁边缘滋养出绿洲。古时的商旅循水草歇脚，驼铃就在一座座绿洲间接续。',
        rule:'点亮西北全部 5 个省级行政区'
    },
    {
        number:'17', title:'万里海疆', group:'九州足迹',
        verse:['潮生千港满','月出万帆明'],
        text:'从辽东的岩岸到南海的红树林，海岸时而伸成岬角，时而退让成湾。每一座港口都守着自己的潮汐。',
        rule:'点亮大陆沿海 10 地（辽、冀、津、鲁、苏、沪、浙、闽、粤、桂）'
    },
    {
        number:'18', title:'边疆行者', group:'九州足迹',
        verse:['雁渡林间水','风过雪上关'],
        text:'东北的界江、西北的山口、西南的密林，勾勒出陆地边疆的不同景象。这里的路也通向一座座边贸小城。',
        rule:'点亮全部 9 个陆地边境省区'
    },
    {
        number:'19', title:'海岛双璧', group:'九州足迹',
        verse:['椰影摇南海','云涛涌玉山'],
        text:'海南的椰林临着海湾，台湾的群峰从海岸向岛内升起。两座大岛，把山间的云和海上的风收在一起。',
        rule:'点亮海南、台湾'
    },
    {
        number:'20', title:'京津沪渝', group:'九州足迹',
        verse:['京华开画轴','江海接津梁'],
        text:'北京看中轴，天津沿海河，上海望浦江，重庆见两江交汇。四座直辖市，各有一条读城的线索。',
        rule:'点亮北京、天津、上海、重庆'
    },
    {
        number:'21', title:'港澳双城', group:'九州足迹',
        verse:['海接双城月','舟分两岸灯'],
        text:'珠江口两侧，香港的渡轮穿行于高楼之间，澳门的石板路转入小广场。入夜，海面映出两城灯火。',
        rule:'点亮香港、澳门'
    },
    {
        number:'22', title:'高原初见', group:'山河壮游',
        verse:['长坡收树影','高野放云行'],
        text:'山路升上开阔的高地，远近的山梁向两侧舒展。云在草甸上投下阴影，风一吹，明暗便换了位置。',
        rule:'地面拍摄海拔达到 3,000 米'
    },
    {
        number:'23', title:'云端行者', group:'山河壮游',
        verse:['云从肩畔过','路向岭头斜'],
        text:'在高山垭口，风把云雾推过山脊。站在同一个地方，眼前的谷地一会儿被遮住，一会儿又完整地显现。',
        rule:'地面拍摄海拔达到 4,000 米'
    },
    {
        number:'24', title:'世界屋脊', group:'山河壮游',
        verse:['群峰齐向日','一镜纳高寒'],
        text:'在被称作世界屋脊的青藏高原，宽阔的谷地本身就高踞云端。放眼望去，雪峰仍从这片高地上拔起。',
        rule:'地面拍摄海拔达到 5,000 米'
    },
    {
        number:'25', title:'凌云之境', group:'山河壮游',
        verse:['风裁峰顶雪','光刻石间纹'],
        text:'高山上的风卷起细雪，越过山脊时拉出长长的雪雾。背风处的岩石仍露着深色棱角，衬出雪的轻盈。',
        rule:'地面拍摄海拔达到 5,500 米'
    },
    {
        number:'26', title:'极境之巅', group:'山河壮游',
        verse:['天深蓝近墨','雪静白生辉'],
        text:'深蓝的天幕下，冰雪把日光反射得格外明亮。这枚章所记的高度，取自按下快门时相机所在的地面。',
        rule:'地面拍摄海拔达到 6,000 米'
    },
    {
        number:'27', title:'四季重逢', group:'山河壮游',
        verse:['一城逢四季','岁岁有新枝'],
        text:'梅花、荷叶、枫红与松雪，在一株树上相逢。记下同一座城的四季，春天和冬天也可以隔着许多年。',
        rule:'同一城市集齐春、夏、秋、冬的旅行照片，可跨年'
    },
    {
        number:'28', title:'五岳寻踪', group:'华夏名胜',
        verse:['松风过五岳','云起各成峰'],
        text:'东岳泰山、西岳华山、南岳衡山、北岳恒山、中岳嵩山。五峰从云海中升起，崖边一株松，迎着初升的红日。',
        rule:'到访泰山、华山、衡山、恒山、嵩山'
    },
    {
        number:'29', title:'三山揽胜', group:'华夏名胜',
        verse:['松生千尺壁','瀑落半空烟'],
        text:'黄山的松从石缝探出，庐山的云雾漫过山径。雁荡山的大龙湫从高崖垂落，细时如丝，盛时如练。',
        rule:'到访黄山、庐山、雁荡山'
    },
    {
        number:'30', title:'佛国名山', group:'华夏名胜',
        verse:['古木深藏殿','潮音远和钟'],
        text:'五台山的台顶、峨眉山的云海、普陀山的潮声、九华山的峰林，四方山海间都留有古寺与石阶。',
        rule:'到访五台山、峨眉山、普陀山、九华山'
    },
    {
        number:'31', title:'道法自然', group:'华夏名胜',
        verse:['道院依崖立','松声入牖来'],
        text:'武当山的殿宇顺山势而建，青城山的古道隐入林间。到了龙虎山和齐云山，丹霞赤壁又为宫观添了一抹红。',
        rule:'到访武当山、青城山、龙虎山、齐云山'
    },
    {
        number:'32', title:'五湖烟波', group:'华夏名胜',
        verse:['雁落芦花白','舟分湖水青'],
        text:'五大淡水湖散布在长江、淮河流域。水位随季节起落，湖滩时隐时现，候鸟在浅水和芦苇间觅食。',
        rule:'到访鄱阳湖、洞庭湖、太湖、洪泽湖、巢湖'
    },
    {
        number:'33', title:'长江三峡', group:'华夏名胜',
        verse:['一江穿石壁','两岸送行舟'],
        text:'顺江东下，瞿塘峡的夔门迎面而立，巫峡的群峰次第展开，西陵峡里水路几度转弯。三峡也有三种看山的角度。',
        rule:'到访瞿塘峡（含夔门）、巫峡、西陵峡'
    },
    {
        number:'34', title:'雪域明珠', group:'华夏名胜',
        verse:['雪落千峰白','天开三湖青'],
        text:'纳木错、羊卓雍错、玛旁雍错。三座高原湖泊的蓝与绿，被收进同一片珐琅湖面，飞鹤掠过雪峰的倒影。',
        rule:'到访纳木错、羊卓雍错、玛旁雍错'
    },
    {
        number:'35', title:'四大古都', group:'华夏名胜',
        verse:['残砖留旧篆','新柳拂宫墙'],
        text:'北京的中轴、西安的城墙、洛阳的都城遗址、南京的城门，留下了古人如何营建一座都城的线索。',
        rule:'点亮北京、西安、洛阳、南京'
    },
    {
        number:'36', title:'古城遗韵', group:'华夏名胜',
        verse:['旧铺开长街','清溪绕短墙'],
        text:'平遥的票号、丽江的水巷、阆中的临江街市、徽州的白墙黑瓦，记下四座古城不同的日常。',
        rule:'到访平遥古城、丽江古城、阆中古城、徽州古城'
    },
    {
        number:'37', title:'石窟千年', group:'华夏名胜',
        verse:['一凿开岩壁','千年见衣纹'],
        text:'莫高窟的壁画、云冈与龙门的石刻、麦积山的泥塑，留住了古代工匠笔尖的颜色和指下的衣褶。',
        rule:'到访莫高窟、云冈石窟、龙门石窟、麦积山石窟'
    },
    {
        number:'38', title:'江南三楼', group:'华夏名胜',
        verse:['楼高邀远岫','水阔见归帆'],
        text:'黄鹤楼望长江，岳阳楼临洞庭，滕王阁俯瞰赣江。三座名楼因诗文传诵，登楼时也能读到一幅水乡长卷。',
        rule:'到访黄鹤楼、岳阳楼、滕王阁'
    },
    {
        number:'39', title:'万里双关', group:'华夏名胜',
        verse:['东临渤海，西望祁连','万里长城，双关相望'],
        text:'从山海关的潮声，到嘉峪关的风沙。长城在两座关楼间蜿蜒，一端落入海浪，一端伸向大漠。',
        rule:'到访山海关、嘉峪关'
    },
    {
        number:'40', title:'河西四郡', group:'华夏名胜',
        verse:['关外驼铃远','城边雪岭长'],
        text:'祁连山北麓，武威、张掖、酒泉、敦煌沿河西走廊自东向西排开。雪水滋养的绿洲，曾为丝路商队提供歇脚处。',
        rule:'到访武威、张掖、酒泉、敦煌'
    },
    {
        number:'41', title:'江南六镇', group:'华夏名胜',
        verse:['一棹穿桥影','六镇枕水眠'],
        text:'周庄、同里、甪直、西塘、乌镇、南浔。粉墙黛瓦沿河铺开，乌篷船划过石桥，水里又多了一座江南。',
        rule:'到访周庄、同里、甪直、西塘、乌镇、南浔'
    }
];
````

</details>

<details>
<summary><code>m6/medals/collection.css</code></summary>

````css
/* Pale collection gallery and individual medal details */
body.museum{display:block;--stage:min(47vw,clamp(414px,66svh,690px));--h:54px;--foot:0;background-color:#0b1822;overflow-x:clip}
.museum{scrollbar-color:#56584d #101d26;scrollbar-width:thin}
.museum button:focus-visible,.museum select:focus-visible{outline:2px solid #e8cd94;outline-offset:4px}
.museum header{position:sticky;top:0;z-index:20;height:var(--h);padding:0 4vw;background:linear-gradient(100deg,#102633,#0a1723);box-shadow:0 5px 20px #020a111f}
.museum #overview{height:35px;padding:0 15px 0 9px;gap:5px;font-size:14px;letter-spacing:.06em;white-space:nowrap;border:1px solid #e5c17b55;background:#e4bc7410;color:#f2d8a5}
.museum #overview:hover{border-color:#dab477aa;background:#e4bc7424;color:#ffeac2}
.museum #overview svg{width:17px;stroke-width:1.9}
.museum #prev,.museum #next{color:#dec89f}
.museum #prev:hover,.museum #next:hover{background:#e4bc741a;border-color:#dab477aa;color:#ffeac2}
.museum:not(.focus) #stage{touch-action:pan-y}
.museum :focus{scroll-margin-top:calc(var(--h) + 8px)}
/* Keep the back control at top left in close-up view. The rest of the medal remains draggable. */
.museum.focus header{visibility:visible;background:none;border:0;box-shadow:none;pointer-events:none;height:86px}
.museum.focus header nav{display:none}
.museum.focus #overview{pointer-events:auto;background:#0b1820ed}
.museum.focus #focusLabel{left:50%;transform:translateX(-50%);white-space:nowrap}
.museum #gallery{grid-template-columns:51% 49%;min-height:0;padding:2vh 3vw 3vh;max-width:1490px}
.museum #story{margin:0 auto;padding:0;width:90%;max-width:485px}
.museum .heading{margin:clamp(8px,1.8vh,20px) 0 1.8vh}
.museum .heading h1{font-size:clamp(38px,min(4.3vw,6.2vh),70px)}
.museum #verse{font-size:clamp(19px,min(1.9vw,2.9vh),28px);line-height:1.55}
.museum #text{font-size:clamp(13px,1vw,16px);margin:1.5vh 0 2vh;line-height:1.85}
.museum #actions button{height:42px}
.museum #tip{top:96%}
.museum #prev,.museum #next{border-radius:50%;border:1px solid var(--line);width:34px;min-width:34px;height:34px}
.museum select{background:#122430;color:#f2d7a6;border:1px solid #ccb27855;border-radius:7px;font:14px "Microsoft YaHei UI",sans-serif;padding:8px 16px;cursor:pointer}
.museum #landscape{opacity:.73}
.wall,.places{width:min(90%,1540px);margin:auto;padding-bottom:72px}
.hero{display:flex;align-items:center;justify-content:space-between;gap:30px;padding:clamp(28px,4vh,55px) 0 28px}
.intro{width:34%;min-width:270px;max-width:465px}
.heroName{font:400 clamp(40px,4.1vw,70px)/1.2 var(--kai);letter-spacing:.13em;color:#f7ead1;display:flex;align-items:center;gap:8px}
.heroName .seal{font-size:14px}
.summary{font-size:14px;color:#aababf;margin:16px 0 8px;display:flex;align-items:baseline;gap:7px}
.summary b{font:30px Georgia;color:#f6d594}
.summary span{margin-left:auto;letter-spacing:.08em;color:#d9c19b;font:16px Georgia}
.progress{height:4px;background:#9babb926;border-radius:10px;overflow:hidden}
.progress i{height:100%;display:block;background:linear-gradient(90deg,#a97a45,#fbdea2)}
.recent{display:flex;align-items:center;gap:clamp(22px,3vw,66px)}
.miniLabel{writing-mode:vertical-rl;letter-spacing:.32em;font:16px var(--serif);color:#dfc18e;padding-left:16px;border-left:1px solid var(--line)}
.menus{display:flex;align-items:center;gap:clamp(23px,3.5vw,70px);border-block:1px solid var(--line);min-height:59px}
.menus button{position:relative;color:#a8b9c3;height:59px;letter-spacing:.1em;font-size:15px}
.menus button[aria-pressed=true],.menus button:hover{color:#ffe0a6}
.menus button[aria-pressed=true]:after{content:"";position:absolute;bottom:-1px;width:100%;height:2px;background:var(--gold);box-shadow:0 -4px 18px #edc78555}
.menus select,.seriesCap select{margin-left:auto}
.seriesCap{display:flex;align-items:center;gap:15px;color:#edd8ac;font:clamp(21px,1.8vw,28px)/1.4 var(--serif);letter-spacing:.14em;margin:32px 0 24px}
.seriesCap:before{content:"";width:7px;height:7px;border:1px solid #d6aa64;transform:rotate(45deg);background:#b08a52;box-shadow:inset 0 0 0 2px #13212c}
.seriesCap small{color:#b9aa8c;font:15px Georgia;letter-spacing:.1em}
.seriesCap:after{content:"";height:1px;flex:1;background:linear-gradient(90deg,var(--line),transparent)}
.cases{display:grid;grid-template-columns:repeat(auto-fill,minmax(clamp(155px,14vw,228px),1fr));gap:clamp(29px,4.5vh,55px) 12px}
.medallion{display:flex;flex-direction:column;gap:5px;position:relative;min-width:0;color:#d5dbe0;border-radius:12px}
.bezel{border-radius:50%;width:min(92%,13vw,222px);padding:5px;aspect-ratio:1;box-shadow:0 12px 22px #03070b8c;transition:transform .22s,box-shadow .2s;display:block;background:#38444a}
.face{width:100%;height:100%;position:relative;display:block;border-radius:inherit;overflow:hidden;box-shadow:0 0 0 3px #0a1821}
.art,.photo{width:100%;height:100%;object-fit:cover;display:block}
.face img{position:absolute;inset:0;border-radius:50%;object-fit:fill}
[data-level=dark] .face img{filter:grayscale(1) contrast(.92) brightness(.46)}
[data-level=dark] .bezel{background:#35434a}
[data-level=silver] .bezel{background:conic-gradient(#f6cd83 var(--progress),#485961 var(--progress))}
[data-level=silver] .face img{filter:grayscale(1) brightness(.97) contrast(1.08)}
[data-level=gold] .bezel{background:linear-gradient(140deg,#fad88d,#966f38,#fedf9f)}
.medallion:hover .bezel{box-shadow:0 10px 34px #dfb56545}
.face:after{content:"";position:absolute;inset:0;background:radial-gradient(ellipse at var(--reflection,25%) 12%,#fff9da50,transparent 58%);opacity:0;transition:opacity .23s;pointer-events:none}
.medallion:hover .face:after{opacity:1}
.medallion strong{font:400 clamp(17px,1.45vw,24px)/1.4 var(--serif);letter-spacing:.14em;margin:11px 0 0 .14em}
[data-level=gold] strong,.medallion:hover strong{color:#ffe2ae}
.medallion small{font-size:12px;color:#a5b4bf;letter-spacing:.04em}
[data-level=gold] small{color:#ceb282}
.recent .bezel{width:clamp(88px,7.6vw,133px);padding:0;background:none}
.recent .medallion{gap:0}
.recent .medallion strong{font-size:15px;margin-top:10px}
.recent [data-level=sample] small{display:none}
.recent .medallion small{font-size:11px}
.miniPhoto{position:absolute;inset:0 -8px 44px;border-radius:7px;opacity:0;z-index:2;overflow:hidden;box-shadow:0 0 0 1px #c6a16b;transition:opacity .3s}
.recent .medallion:hover .miniPhoto{opacity:1}
.achievement{padding:1.5vh 0 2.4vh;border-top:1px solid var(--line);font-size:14px}
.requirement{color:#e8dec8;line-height:1.6;letter-spacing:.07em}
.achievement .progress{margin:10px 0 7px;height:3px}
.condition{display:flex;justify-content:space-between;color:#e6c796;font-size:13px}
.places{border-top:1px solid var(--line);max-width:1370px}
.places .seriesCap{margin:20px 0}
.placeGrid{display:grid;gap:18px;grid-template-columns:repeat(var(--cols),minmax(0,1fr))}
.site{position:relative;border:1px solid var(--line);border-radius:10px;overflow:hidden;max-width:630px;background:#0d1d29}
.siteImage{width:100%;height:clamp(120px,12vw,254px);display:flex;overflow:hidden;background:radial-gradient(ellipse,#29424f,#10202d)}
.siteImage{position:relative}
.siteImage .art{opacity:.45;filter:grayscale(1);transform:scale(1.8);object-fit:cover}
.artNote{position:absolute;bottom:9px;left:12px;display:block;font-size:11px;padding:3px 8px;background:#081726ba;color:#e9dfcc;border-radius:4px}
.siteImage img{transition:transform .3s}
.siteImage:hover img{transform:scale(1.05)}
.siteCaption{padding:12px 15px 7px;display:flex;align-items:center;gap:6px;justify-content:space-between;flex-wrap:wrap}
.siteCaption strong{font:19px var(--serif);letter-spacing:.07em}
.siteCaption small{color:#a0b2ba;font-size:12px}
.siteCaption .met,.mark{color:var(--gold)}
.mark{font-size:13px;padding:6px 16px 13px}
.mark:hover{color:#fff1cc}
.empty{padding:34px 0;color:var(--muted);text-align:center}
.museum .photoSheet,.museum .photoDetail{width:min(86vw,1120px);max-width:none;max-height:89svh;padding:20px 24px;scrollbar-width:thin}
.dialogTop,.dialogButtons{display:flex;gap:16px;align-items:center;justify-content:flex-end}
.dialogTop h2{margin:0 auto 0 0;font:27px var(--serif)}
.photoSheet .coverHint{margin:10px 0 0;padding-top:12px;line-height:1.7;color:#bcccd2}
.coverHint strong{margin-right:12px;color:var(--gold);font-weight:500}
.coverHint+.error:empty{min-height:6px}
.museum .ask h2{font:22px var(--serif);letter-spacing:.04em}
.dialogTop button,.dialogButtons button{padding:8px 17px;border:1px solid #c3a76770;color:#eed19f;font-size:14px;border-radius:6px}
.dialogButtons .solid{background:#e4c58d;color:#1a2530}
.dialogButtons{margin-top:16px}
.error{color:#ffae96;font-size:14px;min-height:14px}
.pictureGrid{display:grid;grid-template-columns:repeat(auto-fill,minmax(150px,1fr));gap:14px;padding:8px 0}
.picture{display:flex;flex-direction:column;gap:8px;text-align:center;color:var(--muted);font-size:13px}
.picture button:first-child{width:100%;aspect-ratio:4/3;overflow:hidden;border-radius:7px;background:#162937}
.picture.isCover button:first-child{outline:2px solid var(--gold);outline-offset:2px}
.picture button:last-child{color:#f3dbad}
.picture .chosen{color:var(--gold)}
.photoDetail img{display:block;width:100%;height:65svh;object-fit:contain}
body:has(dialog[open]),body.focus{overflow:hidden}
body.focus .places{visibility:hidden}
.earnedNow .bezel{animation:stamp .68s ease-out}
@keyframes stamp{0%{transform:scale(1.28);opacity:.22}65%{transform:scale(.95);filter:brightness(1.4)}100%{transform:scale(1);opacity:1}}
@media(max-width:1120px){
 .wall,.places{width:93%}.museum #story{width:96%}.museum #gallery{grid-template-columns:50% 50%;padding-inline:2%}
 .medallion .bezel{width:92%;max-width:162px}.recent .bezel{width:90px}
 .siteCaption{padding:10px}
}
@media(max-width:760px){
 .museum #gallery{display:flex}.museum #story{max-width:95%}.museum{--stage:min(88vw,49svh,420px)}
 .recent{display:none}.menus{gap:10px;flex-wrap:wrap;padding:10px 0}.menus button{height:34px;font-size:13px}.menus select{margin:0}
 .placeGrid{grid-template-columns:repeat(2,minmax(0,1fr))}.cases{grid-template-columns:repeat(2,1fr)}
 .hero{justify-content:center}.museum #overview span{display:inline}
 .museum header{padding:0 2vw;gap:6px}.museum .achievement{width:100%}
 .museum.focus #focusLabel{display:none}
}

/* Distinguish record candidates by date and distance. */
.museum #fullscreen[hidden],.photoSheet.cropping>:not(.recordCrop){display:none!important}
.photoSheet .picture .nearMeta{font-size:12px;line-height:1.55;display:block;color:#c4d9df;padding:5px 0;white-space:normal}
.photoSheet .picture .cropTrigger{color:#b0deda;display:block;margin:3px auto}
.recordCrop{width:min(420px,80vw);margin:0 auto;display:grid;gap:12px}
.recordCrop .cropSurface{width:100%;aspect-ratio:1.45;position:relative;overflow:hidden;border:1px solid #cfa96e;border-radius:10px;touch-action:none;cursor:grab;user-select:none}
.recordCrop .cropSurface:active{cursor:grabbing}
.recordCrop img{position:absolute;inset:0;height:100%;width:100%;object-fit:cover}
.recordCrop label{display:flex;align-items:center;gap:16px}
.recordCrop input{flex:1;accent-color:#e8c78e}

.recordHint{color:var(--quiet);font-size:14px;margin:10px 0}
.photoSheet .nearMeta{user-select:text}
````

</details>

<details>
<summary><code>m6/medals/collection.js</code></summary>

````javascript
/* The embedded collection reads selected photos through the host bridge. Writes affect M6 only. */
(() => {
'use strict';
const $=id=>document.getElementById(id);
const host=(name,payload={})=>parent.medalHost(name,payload);
const make=(tag,cls='',text='')=>{
    const node=document.createElement(tag);
    if(cls)node.className=cls;
    if(text)node.textContent=text;
    return node;
};
function button(text,action,cls=''){
    const b=make('button',cls,text); b.type='button'; b.onclick=action; return b;
}
const catalog=window.medalCatalog, pieces=catalog.map(info=>{
    const item={...info,uv:[.5,.5,.5,.5],reverse(){return item.back ||= window.medalReverse(item,1024)}};
    return item;
});
let data,byID,choose,leave,current=null,city='',group='全部印记',filter='全部状态';
let origin,activeDialog,wallDirty=false;
const smallArt=new Map(),largeArt=[],wall=make('section','wall'),places=make('section','places');
wall.id='wall';places.id='places';
const gallery=$('gallery'),header=document.querySelector('header');
const info=make('section','achievement');
const picker=make('dialog','photoSheet'),confirmBox=make('dialog','ask'),viewer=make('dialog','photoDetail');
const status=m=>m.earned?'已获得':m.count?'进行中':'未获得';
const badge=n=>data.medals[Number(n)-1];
const ratio=m=>m.count+' / '+m.target+(Number(m.number)>=22&&Number(m.number)<=26?' 米':'');
const limited=new Map();
function notice(text){
    const node=$('notice');node.textContent=text;node.hidden=false;
    clearTimeout(notice.timer);notice.timer=setTimeout(()=>node.hidden=true,3200);
}
function noteError(error){
    const msg=error?.message||'本机资料暂不可用';
    const sheet=document.querySelector('dialog[open] .error');
    if(sheet)sheet.textContent=msg;
    else notice(msg);
}
function fetchSmall(n){
    if(!smallArt.has(n))smallArt.set(n,host('awardArt',{number:n,small:true}).then(r=>r.image)
        .catch(e=>{smallArt.delete(n);throw e}));
    return smallArt.get(n);
}
// Queue visible designs and photos only. Limit concurrency to keep the map responsive.
const queue=[];
let running=0;
const observer=new IntersectionObserver(changes=>{
    for(const entry of changes)if(entry.isIntersecting){
        observer.unobserve(entry.target);queue.push(entry.target);
    }
    pump();
},{rootMargin:'280px'});
async function pump(){
    while(queue.length&&running<3){
        const el=queue.shift();if(!el.isConnected)continue;
        running++;
        showImage(el).catch(()=>{el.hidden=true}).finally(()=>{running--;pump()});
    }
}
async function showImage(el){
    const {art,id}=el.dataset;
    let src;
    if(art)src=await fetchSmall(art);
    else{
        if(!limited.has(id)){
            const revision=data.revision;
            const r=await host('thumbs',{ids:[Number(id)]});
            // Ignore stale thumbnails after selection or rotation so they cannot refill the latest cover cache.
            if(!el.isConnected||data.revision!==revision)return;
            if(limited.size>80)limited.delete(limited.keys().next().value);
            limited.set(id,r.images[id]);
        }
        src=limited.get(id);
    }
    if(src)el.src=src;else el.hidden=true;
}
function thumb(id,n){
    const el=make('img',id?'photo':'art');el.alt='';el.draggable=false;
    if(id)el.dataset.id=id;else el.dataset.art=n;
    observer.observe(el);return el;
}
function clear(node){
    node.querySelectorAll('img').forEach(img=>observer.unobserve(img));
    node.replaceChildren();
}
async function load(piece){
    if(piece.image)return true;
    try{
        const image=new Image();
        image.src=(await host('awardArt',{number:piece.number})).image;
        await image.decode();
        piece.image=image;
        largeArt.push(piece);
        if(largeArt.length>5){const old=largeArt.shift();old.image=null;old.back=null}
        return true;
    }catch{return false}
}
function countLine(m){
    if(m.earned)return m.date?'获得于 '+m.date.replaceAll('-','.'):'已获得';
    return m.count?ratio(m):'尚未获得';
}
function disc(p,m,interactive=true){
    const item=button('',()=>{
        // The same medal may appear in recent awards and the main cabinet. Restore the original focus target after switching medals.
        origin={y:scrollY,number:p.number,section:item.closest('.recent')?'.recent':'.cases'};
        choose(Number(p.number)-1);
    },'medallion');
    item.dataset.number=p.number;item.title=p.rule;
    item.setAttribute('aria-label',p.title+'，'+status(m)+'，'+ratio(m));
    item.dataset.level=m.earned?'gold':m.count?'silver':'dark';
    const bezel=make('span','bezel');
    bezel.style.setProperty('--progress',(m.count/m.target*360)+'deg');
    const face=make('span','face');face.append(thumb(null,p.number));bezel.append(face);
    item.append(bezel,make('strong','',p.title),make('small','',countLine(m)));
    if(interactive&&!matchMedia('(prefers-reduced-motion: reduce)').matches){
        item.onpointermove=e=>{
            const b=item.getBoundingClientRect(),x=(e.clientX-b.left)/b.width,y=(e.clientY-b.top)/b.height;
            bezel.style.transform='perspective(550px) rotateY('+((x-.5)*22)+'deg) rotateX('+((.5-y)*18)+'deg) translateY(-4px)';
            face.style.setProperty('--reflection',(x*114-7)+'%');
        };
        item.onpointerleave=()=>bezel.style.transform='';
    }
    return item;
}
function renderWall(){
    if(!data)return;
    wallDirty=false;
    clear(wall);
    const total=data.medals.filter(m=>m.earned).length;
    const hero=make('div','hero'),text=make('div','intro');
    const title=make('div','heroName','山河印记');
    title.append(make('span','seal','珍藏'));
    const percent=(100*total/41).toFixed(1);
    const summary=make('div','summary','已获得 ');
    summary.append(make('b','',String(total)),document.createTextNode(' / 41 枚'),make('span','',percent+'%'));
    const line=make('div','progress');line.append(make('i'));line.firstChild.style.width=percent+'%';
    text.append(title,summary,line);hero.append(text);
    const latest=data.medals.filter(m=>m.date&&m.earned).sort((a,b)=>b.date.localeCompare(a.date)).slice(0,3);
    const recent=make('div','recent');
    const highlights=latest.length?latest:['28','34','41'].map(badge);
    recent.append(make('div','miniLabel',latest.length?'最近获得':'图案鉴赏'));
    for(const m of highlights){
        const p=pieces[Number(m.number)-1],btn=disc(p,m,false);
        if(!latest.length)btn.dataset.level='sample';
        const cover=m.slots.find(s=>s.cover)?.cover;
        if(cover&&latest.length){
            const tile=make('span','miniPhoto');tile.append(thumb(cover));btn.prepend(tile);
        }
        recent.append(btn);
    }
    hero.append(recent);wall.append(hero);
    const menu=make('div','menus');
    for(const g of ['全部印记','九州足迹','山河壮游','华夏名胜']){
        const b=button(g,()=>{group=g;renderWall()});
        b.setAttribute('aria-pressed',String(group===g));menu.append(b);
    }
    const state=make('select');state.setAttribute('aria-label','获得状态');
    for(const name of ['全部状态','已获得','进行中','未获得'])state.add(new Option(name,name));
    state.value=filter;state.onchange=()=>{filter=state.value;renderWall()};
    menu.append(state);wall.append(menu);
    for(const g of ['九州足迹','山河壮游','华夏名胜']){
        if(group!=='全部印记'&&group!==g)continue;
        const members=pieces.filter(p=>p.group===g);
        const visible=members.filter(p=>filter==='全部状态'||filter===status(badge(p.number)));
        if(!visible.length)continue;
        const section=make('section','series'),cap=make('div','seriesCap',g);
        cap.append(make('small','',members.filter(p=>badge(p.number).earned).length+' / '+members.length));
        const grid=make('div','cases');
        for(const piece of visible){
            const tile=disc(piece,badge(piece.number));
            if(data.newly?.includes(piece.number))tile.classList.add('earnedNow');
            grid.append(tile);
        }
        section.append(cap,grid);wall.append(section);
    }
    if(!wall.querySelector('.cases'))wall.append(make('div','empty','此分类下暂无'+filter+'的印记'));
}
function home(){
    current=null;
    document.body.classList.remove('viewing');
    header.hidden=gallery.hidden=places.hidden=true;wall.hidden=false;
    if(wallDirty)renderWall();
    if(origin){
        window.scrollTo(0,origin.y);
        const source=wall.querySelector(origin.section+' [data-number="'+origin.number+'"]');
        // Manual confirmation can move a medal outside the active filter. Prefer another visible medal for focus.
        const target=source||[...wall.querySelectorAll('.cases .medallion')].find(el=>{
            const b=el.getBoundingClientRect();return b.top>=0&&b.bottom<=innerHeight;
        })||wall.querySelector('.menus select');
        target?.focus({preventScroll:true});
        origin=null;
    }
}
function enter(piece){
    const entering=!current;
    current=piece;city='';
    wall.hidden=true;gallery.hidden=header.hidden=places.hidden=false;
    document.body.classList.add('viewing');
    paintDetail();window.scrollTo(0,0);
    if(entering)$('stage').focus({preventScroll:true});
}
function sequence(){
    if(origin?.section==='.recent')return [...wall.querySelectorAll('.recent [data-number]')].map(b=>Number(b.dataset.number)-1);
    return pieces.flatMap((p,i)=>(group==='全部印记'||p.group===group)&&
        (filter==='全部状态'||status(badge(p.number))===filter)?[i]:[]);
}
function adjacent(index,step){
    const ids=sequence();
    if(!ids.length)return index;
    const i=ids.indexOf(index);
    return i<0?(step>0?ids[0]:ids.at(-1)):ids[(i+step+ids.length)%ids.length];
}
function paintDetail(){
    const ids=sequence();
    $('prev').disabled=$('next').disabled=!ids.length||(ids.length===1&&ids[0]===Number(current.number)-1);
    const m=badge(current.number);
    const state=m.earned?'已获得':m.count?'进行中':'未获得';
    clear(info);
    const title=make('div','requirement',current.rule);
    const bar=make('div','progress');bar.append(make('i'));bar.firstChild.style.width=(m.count/m.target*100)+'%';
    const condition=make('div','condition',state+(m.date?' · '+m.date:''));
    condition.append(make('span','',ratio(m)));
    info.append(title,bar,condition);
    clear(places);
    let rows=m.slots;
    const head=make('div','seriesCap',m.cities?'一城四季':m.number<='09'?'已点亮地区':m.number<='21'?'地区足迹':m.number<='26'?'海拔足迹':'名胜足迹');
    if(m.cities?.length){
        const selector=make('select');selector.setAttribute('aria-label','四季城市');
        for(const c of m.cities)selector.add(new Option(c.label+' · '+c.slots.filter(s=>s.met).length+'/4',c.label));
        if(city&&m.cities.some(c=>c.label===city))selector.value=city;
        selector.onchange=()=>{city=selector.value;paintDetail()};
        rows=m.cities[selector.selectedIndex].slots;head.append(selector);
    }
    places.append(head);
    const grid=make('div','placeGrid');grid.style.setProperty('--cols',Math.max(1,Math.min(rows.length,5)));
    for(const [index,s] of rows.entries()){
        const card=make('article','site');
        const seat=button('',()=>openSheet(s),'siteImage');
        seat.disabled=!s.ids.length;
        if(s.cover)seat.append(thumb(s.cover));
        else{
            // Use grayscale crops of the medal art, with plum, lotus, maple and snow for the seasons. Never substitute portraits for missing scenery.
            const crops={'27':[[27,26],[29,73],[74,72],[71,27]],'39':[[68,43],[32,43]]};
            const [x,y]=crops[current.number]?.[index]||[31+index*17%39,33+index*13%35];
            const scene=thumb(null,current.number);
            scene.style.objectPosition=x+'% '+y+'%';
            scene.style.transformOrigin=x+'% '+y+'%';
            seat.append(scene,make('span','artNote',s.ids.length?'章面插画 · 查看照片':'章面插画'));
        }
        seat.setAttribute('aria-label',s.label+(s.ids.length?' · 查看相关照片':''));
        const caption=make('div','siteCaption');
        caption.append(make('strong','',s.label),make('small',s.met?'met':'',
            s.manual?'本人确认':s.met?'已达成':s.ids.length?'尚未达成':'待探索'));
        card.append(seat,caption);
        if(s.canConfirm){
            const mark=button(s.manual?'撤销确认':'我去过',()=>confirmVisit(s),'mark');
            card.append(mark);
        }else if(s.ids.length)card.append(button(s.pinned?'查看照片 · 自选封面':'查看照片',()=>openSheet(s),'mark'));
        grid.append(card);
    }
    if(!rows.length)grid.append(make('div','empty',m.cities?'暂无同时具有城市和拍摄月份的收录照片':'暂无可用的足迹'));
    places.append(grid);
}
function confirmVisit(s){
    clear(confirmBox);
    const what=s.manual?'撤销本人确认':'确认到访';
    confirmBox.append(make('h2','',what+' · '+s.label),make('p','',s.manual?
        '只撤销这条印记的手动记录。已有的拍摄证据会继续生效。':
        '只记录你到访过这里，不补写时间，不更改地图、照片或分类。'));
    const controls=make('div','dialogButtons');
    controls.append(button('取消',()=>confirmBox.close()),button(what,async e=>{
        e.currentTarget.disabled=true;
        try{const next=await host('awardConfirm',{key:s.key,visited:!s.manual,revision:data.revision});
            confirmBox.close();update(next)}
        catch(err){controls.lastChild.disabled=false;noteError(err)}
    },'solid'));
    confirmBox.append(make('div','error'),controls);confirmBox.showModal();
}
let fromRecord=false,photoTicket=0;
function openSheet(s,record=false){
    fromRecord=record;
    picker.classList.remove('cropping');
    activeDialog=s;
    clear(picker);
    const cap=make('div','dialogTop');
    cap.append(make('h2','',s.label),button('关闭',()=>picker.close()));
    picker.append(cap);
    if(record){
        picker.append(make('p','recordHint', (s.pinned?'已固定封面。':'自动优先选纪录原照或同日风景。')+'候选来自纪录点附近 250 米。更换封面不影响纪录。'));
    }else{
        const hint=make('p','coverHint');
        hint.append(make('strong','',s.pinned?'封面已固定':'自动封面'),
            document.createTextNode(s.pinned?'收录新照片时仍保留这张。恢复自动选择后，系统会重新挑选。':
                '收录更有代表性的风景照后，封面可自动更新。手动选图可固定封面。'));
        picker.append(hint);
    }
    picker.append(make('div','error'));
    const list=make('div','pictureGrid');picker.append(list);
    const save=async (id,focus=null)=>{
        if(picker.dataset.saving)return;
        picker.dataset.saving='1';
        try{
            const next=await host('awardCover',{key:s.key,id,revision:data.revision,...(focus?{focus}:{})});
            update(next,true);
            if(picker.open&&activeDialog===s)picker.close();
        }catch(e){noteError(e)}
        finally{delete picker.dataset.saving}
    };
    if(s.pinned)cap.insertBefore(button('恢复自动封面',()=>save(null),'restore'),cap.lastChild);
    const ids=s.ids.filter(id=>!record||byID.get(id)==='风景照');
    for(const id of ids){
        const frame=make('div','picture');
        const b=button('',()=>openPhoto(ids,id));b.setAttribute('aria-label','放大查看照片');
        b.append(thumb(id));frame.append(b);
        if(record){
            const info=s.info?.find(x=>x.id===id);
            if(info)frame.append(make('small','nearMeta',[info.role,info.date,info.distance?'约 '+info.distance+' 米':''].filter(Boolean).join(' · ')));
        }
        if(byID.get(id)==='风景照'){
            const chosen=s.cover===id;
            if(chosen)frame.classList.add('isCover');
            const label=chosen?(s.pinned?'自选封面':'固定为封面'):'设为封面';
            const use=button(label,()=>save(id),chosen?'chosen':'');
            use.disabled=chosen&&s.pinned;frame.append(use);
            if(record)frame.append(button('调整构图',()=>cropRecord(s,id,focus=>save(id,focus)),'cropTrigger'));
        }else frame.append(make('span','','单人照'));
        list.append(frame);
    }
    if(!ids.length)list.append(make('div','empty','暂无可选的风景照'));
    if(!picker.open)picker.showModal();
}
async function cropRecord(slot,id,save){
    if(picker.querySelector('.recordCrop'))return;
    const pane=make('div','recordCrop');
    picker.append(pane);
    const stage=make('div','cropSurface');
    const img=make('img');img.alt='封面预览';img.draggable=false;
    stage.append(img);pane.append(make('h3','','拖动照片调整构图'),stage);
    const value=slot.cover===id&&slot.focus?[...slot.focus]:[50,50];
    const sliders=['水平取景','垂直取景'].map((label,i)=>{
        const box=make('label','',label),slider=make('input');
        slider.type='range';slider.min='0';slider.max='100';slider.value=value[i];
        slider.oninput=()=>{value[i]=Number(slider.value);paint()};
        box.append(slider);pane.append(box);return slider;
    });
    function paint(){img.style.objectPosition=value.join('% ')+'%';sliders.forEach((v,i)=>v.value=value[i])}
    const close=()=>{pane.remove();picker.classList.remove('cropping')};
    const controls=make('div','dialogButtons');
    const confirm=button('保存并固定',async()=>{close();await save(value)},'solid');
    confirm.disabled=true;
    controls.append(button('取消',close),button('居中',()=>{value.fill(50);paint()}),confirm);
    pane.append(controls);picker.classList.add('cropping');
    const size=parent.document.querySelector('[data-point="'+slot.key.slice(2)+'"] .recordGo :is(.thumb,.recordArt)')?.getBoundingClientRect();
    if(size?.width&&size.height)stage.style.aspectRatio=size.width+'/'+size.height;
    try{
        const r=await host('preview',{id,full:false});if(!r.image)throw Error();img.src=r.image;await img.decode();
        if(!pane.isConnected)return;
        confirm.disabled=false;paint();sliders[0].focus();
    }catch{close();return noteError(new Error('无法读取封面预览'))}
    let drag;
    stage.onpointerdown=e=>{
        stage.setPointerCapture(e.pointerId);
        const w=stage.clientWidth,h=stage.clientHeight,k=Math.max(w/img.naturalWidth,h/img.naturalHeight);
        drag={at:[e.clientX,e.clientY],pos:[...value],extra:[k*img.naturalWidth-w,k*img.naturalHeight-h]};
    };
    stage.onlostpointercapture=()=>{drag=null};
    stage.onpointermove=e=>{
        if(!drag)return;
        [e.clientX,e.clientY].forEach((v,i)=>{
            if(drag.extra[i]>1)value[i]=Math.round(Math.max(0,Math.min(100,drag.pos[i]-(v-drag.at[i])*100/drag.extra[i])));
        });
        paint();
    };
}
async function openPhoto(ids,id){
    const token=++photoTicket;clear(viewer);
    const pos=ids.indexOf(id);
    const image=make('img');image.alt='正在读取照片';
    const controls=make('div','dialogButtons');
    const move=step=>openPhoto(ids,ids[(pos+step+ids.length)%ids.length]);
    if(ids.length>1)controls.append(button('上一张',()=>move(-1)),button('下一张',()=>move(1)));
    controls.append(button('关闭',()=>viewer.close(),'solid'));
    viewer.append(image,controls);
    viewer.onkeydown=e=>{
        if(e.key==='ArrowLeft')move(-1);
        if(e.key==='ArrowRight')move(1);
    };
    if(!viewer.open)viewer.showModal();
    try{const r=await host('preview',{id,full:true});
        if(token===photoTicket&&viewer.open){if(!r.image)throw Error();image.src=r.image;image.alt='相关照片'}}
    catch{image.alt='照片暂时不可用'}
}
function update(next,ownChange=false){
    if(!next?.medals||next.medals.length!==41)throw Error('印记清单暂不可用');
    if(data&&next.revision<data.revision)return;
    if(data&&next.revision!==data.revision){
        limited.clear();
        if(!ownChange){viewer.close();picker.close();confirmBox.close()}
    }
    data=next;byID=new Map(data.photos.map(p=>[p.id,p.kind]));
    if(current){wallDirty=true;paintDetail()}else renderWall();
    if(next.newly?.length){
        notice('新获得 · '+next.newly.map(n=>pieces[Number(n)-1].title).join('、'));
        if(current&&next.newly.includes(current.number)&&!matchMedia('(prefers-reduced-motion: reduce)').matches)
            $('stage').animate([{transform:'scale(1.06)',filter:'brightness(1.4)'},{transform:'scale(1)'}],{duration:520});
    }
}
function start(select,back){
    choose=select;leave=back;
    document.title='山河印记';
    document.body.classList.add('museum');
    document.querySelector('footer').hidden=true;
    header.before(wall);gallery.after(places);document.body.append(picker,confirmBox,viewer);
    header.querySelector('.identity').remove();header.querySelector('.collectionName').remove();
    $('story').insertBefore(info,$('actions'));
    const overview=$('overview');overview.querySelector('span').textContent='返回收藏馆';
    overview.querySelector('use').setAttribute('href','#back');
    overview.removeAttribute('aria-pressed');
    overview.setAttribute('aria-label','返回收藏馆');
    overview.title='返回收藏馆';
    overview.onclick=leave;
    header.prepend(overview);
    $('fullscreen').hidden=true;
    $('fullscreen').onclick=()=>parent.document.getElementById('full').click();
    header.querySelector('nav').prepend($('prev'),$('next'));
    $('helpBox').querySelector('.kicker').textContent='山河印记 · 月白';
    $('helpBox').querySelector('p').textContent='收藏馆按获得进度展示深灰、银色和金色。打开详情可鉴赏完整珐琅原色。';
    $('helpBox').querySelector('dd:last-child').textContent='按 ← 和 → 切换奖章，按 R 恢复角度。';
    picker.onclose=()=>{
        activeDialog=null;
        if(fromRecord){fromRecord=false;parent.AtlasMedals.close()}
    };
    window.hideMedalDialogs=()=>{
        fromRecord=false;
        for(const dlg of document.querySelectorAll('dialog[open]'))dlg.close();
    };
    document.addEventListener('keydown',e=>{if(e.key==='F11'){e.preventDefault();$('fullscreen').click()}});
    home();
    wall.append(make('div','empty','正在整理山河印记…'));
    // The parent window sends the map snapshot version after the iframe loads.
    window.updateAwards=update;
    window.viewRecord=async key=>{
        if(!data)update(await host('awards'));
        const record=data.records.find(r=>r.key===key);
        if(record)openSheet(record.slot,true);
    };
}
window.medalBook={pieces,load,enter,home,start,adjacent};
})();
````

</details>

<details>
<summary><code>m6/medals/gallery.css</code></summary>

````css
*{box-sizing:border-box}
:root{color-scheme:dark;--ink:#09121b;--paper:#f4ebd7;--gold:#e8c991;--muted:#adc0c5;--line:#e0c79430;--serif:"STZhongsong","Songti SC",SimSun,serif;--kai:"STKaiti","KaiTi","STZhongsong",serif;--h:clamp(62px,8.5vh,88px);--foot:clamp(138px,21.5vh,220px);--stage:min(calc(100svh - var(--h) - var(--foot) - 1.5rem),53vw,800px)}
body{margin:0;min-height:100svh;background:var(--ink);color:var(--paper);font:15px/1.6 "Microsoft YaHei UI","PingFang SC",sans-serif;display:grid;grid-template-rows:var(--h) 1fr auto;isolation:isolate;user-select:none;overflow-x:hidden}
[hidden],#defs{display:none!important}
button{border:0;display:inline-flex;align-items:center;justify-content:center;gap:9px;cursor:pointer;font:inherit;color:inherit;background:transparent;padding:0;transition:background .2s,color .2s,border-color .2s,box-shadow .2s;-webkit-tap-highlight-color:transparent}
button:focus-visible,#stage:focus-visible{outline:2px solid #ffe094;outline-offset:4px}
button:disabled{opacity:.38;cursor:default}
svg{width:21px;height:21px;fill:none;stroke:currentColor;stroke-width:1.55;stroke-linecap:round;stroke-linejoin:round;flex:none}
#landscape{position:fixed;inset:0;z-index:-1;background:radial-gradient(ellipse 47% 67% at 31% 39%,#29434985,transparent 81%),radial-gradient(ellipse 84% 87% at 37% 49%,#122632,#08141f 68%,#07111a);overflow:hidden;pointer-events:none}
#mountains{position:absolute;inset:0;width:100%;height:100%}
header{display:flex;align-items:center;padding:0 clamp(26px,5vw,108px);gap:24px;border-bottom:1px solid var(--line);background:#07121e46}
.identity,.collectionName{display:flex;align-items:center;white-space:nowrap;line-height:1;font-family:var(--serif);letter-spacing:.14em}
.identity{color:var(--gold);font-size:22px;gap:14px}
.logo{width:44px;height:37px;stroke:none}
.collectionName{border-left:1px solid #dec49650;padding-left:25px;font-size:17px;letter-spacing:.2em}
nav{margin-left:auto;display:flex;align-items:center;gap:13px}
nav button{height:38px;min-width:36px;color:#dddcd2;font-size:14px;letter-spacing:.06em}
nav button:hover,#dismiss:hover{color:#ffe2a9}
#overview{padding:0 12px;border-radius:19px;color:var(--gold)}
#overview[aria-pressed=true]{background:#dbbc821a}
#overview svg{width:18px}
#gallery{width:min(100%,1560px);margin:auto;display:grid;grid-template-columns:56% 44%;align-items:center;padding:12px 4vw;min-height:calc(100svh - var(--h) - var(--foot));position:relative}
#display{position:relative;display:grid;place-items:center;height:var(--stage);isolation:isolate}
#stage{margin:0;position:relative;width:var(--stage);height:var(--stage);grid-area:1/1;cursor:grab;touch-action:none;outline:none}
#stage:active{cursor:grabbing}
#coin{display:block;position:absolute;inset:0;width:100%;height:100%}
#setting{position:absolute;border:1px solid #dab67535;border-radius:50%;height:91%;aspect-ratio:1;pointer-events:none;opacity:.9}
#setting:after,#setting:before{content:'';position:absolute;border-radius:50%}
#setting:before{inset:1.7%;border:1px dashed #e9ca843f}
#setting:after{inset:5.3%;box-shadow:0 0 45px 1px #e4ae571e;border:1px solid #e7ca863a}
#setting i{position:absolute;display:block;width:8px;aspect-ratio:1;transform:translate(-50%,-50%) rotate(45deg);background:#bea87d;border:2px solid #203338;outline:1px solid #bea87d}
#setting i:nth-child(1){left:50%}#setting i:nth-child(2){left:100%;top:50%}#setting i:nth-child(3){left:50%;top:100%}#setting i:last-child{top:50%}
#shadow{position:absolute;top:86%;height:9%;width:60%;background:radial-gradient(ellipse,#01040598,transparent 66%);filter:blur(6px);pointer-events:none}
#tip{position:absolute;top:97%;margin:0;display:flex;align-items:center;justify-content:center;gap:8px;color:#b7c7cc;font-size:12px;letter-spacing:.1em;pointer-events:none;text-shadow:0 1px 3px #000}
#tip svg{width:15px;height:15px}
#story{width:min(86%,450px);margin:0 auto 0 8%;position:relative;z-index:1;padding:12px 0}
.kicker{font-size:13px;letter-spacing:.2em;line-height:1.4;display:flex;align-items:center;gap:14px;color:var(--gold)}
.kicker i{width:46px;height:1px;background:linear-gradient(90deg,#d7ac649c,#e7c69050);position:relative}
.kicker i:after{content:'';background:#c8a575;width:4px;height:4px;position:absolute;left:0;top:-1.5px;transform:rotate(45deg)}
#serial{font-family:Georgia,serif;font-size:14px;letter-spacing:.13em}
.heading{display:flex;align-items:center;margin:clamp(12px,2.45vh,32px) 0 clamp(16px,2.8vh,31px);gap:8px}
h1,h2{margin:0;font:400 clamp(42px,min(4.8vw,7.9vh),84px)/1.22 var(--serif);letter-spacing:.125em}
h1{color:#ffefd2;text-shadow:0 3px 16px #04090a7f}
.seal{align-self:center;font:600 clamp(14px,1.2vw,18px)/1.05 var(--kai);border-radius:4px 3px 5px 2px;padding:3px 2px 3px 3px;writing-mode:vertical-rl;letter-spacing:.06em;transform:rotate(3deg);color:#ffdbad;background:#a64132;box-shadow:inset 0 0 0 1.5px #a64132,inset 0 0 0 2.3px #e6a680;text-shadow:0 1px #973425}
#verse{font:normal clamp(20px,min(2vw,3vh),28px)/1.6 var(--kai);color:#e7cb96;letter-spacing:.1em}
#text{line-height:2;letter-spacing:.065em;font-size:clamp(14px,1.08vw,17px);color:#b9c8cd;margin:clamp(11px,2vh,24px) 0 clamp(20px,4vh,44px);max-width:27em;text-wrap:pretty}
#actions{display:flex;gap:14px}
#actions button,#leave,.zoomBar{border:1px solid #c6b28969;color:#eed7ad;border-radius:7px;height:46px;font-size:14px;letter-spacing:.065em;padding:0 19px;white-space:nowrap;background:#0b1820c9}
#actions button:hover,#leave:hover,.zoomBar button:hover{background:#263334;color:#ffe6b7;border-color:var(--gold)}
#actions #flip{background:linear-gradient(110deg,#f7dfad,#d6af74);color:#2e220f;border-color:#f8da9f}
#actions #flip:hover{background:#ffe5b6;box-shadow:0 0 24px #d7b16c30}
#actions #reset{width:46px;padding:0}
#actions button svg{width:19px}
footer{width:100%;min-height:var(--foot);position:relative;display:flex;align-items:center;justify-content:center;gap:clamp(28px,5vw,88px);padding:12px 5vw 10px;background:linear-gradient(#0814209c,#061019f4);border-top:1px solid #cdb78438}
footer>button{border-radius:50%;color:#e6ce9d;width:40px;height:40px;border:1px solid #c3ac784f}
footer>button:hover{border-color:#eed3a0;background:#eacd9510}
#next svg{transform:scaleX(-1)}
#shelf{display:flex;align-items:stretch;gap:clamp(18px,3.4vw,70px)}
#shelf button{position:relative;display:flex;flex-direction:column;gap:clamp(7px,1.1vh,14px);padding:0 .65em 5px;font:400 clamp(14px,1.1vw,18px)/1.5 var(--serif);letter-spacing:.12em;color:#aab7bb;white-space:nowrap}
.thumb{display:block;position:relative;border-radius:50%;width:clamp(76px,min(8.15vw,12vh),138px);aspect-ratio:1;box-shadow:0 8px 13px #0007;transition:transform .3s,filter .3s,box-shadow .35s;filter:brightness(.78) saturate(.8)}
.thumb img{position:absolute;height:100%;width:100%;left:0;top:0;display:block;object-fit:fill;pointer-events:none}
.trim{position:absolute;inset:0;border-radius:50%;overflow:hidden}
#shelf button[aria-pressed=true],#shelf button:hover{color:#ffdda3}
#shelf button[aria-pressed=true] .thumb,#shelf button:hover .thumb{box-shadow:0 0 0 4px #091622,0 0 0 5px #cba869,0 0 28px #deb16d47;filter:none;transform:translateY(-3px)}
#shelf button[aria-pressed=true]:after{content:'';display:block;position:absolute;width:44px;height:1px;background:linear-gradient(90deg,transparent,#edd091,transparent);bottom:-5px}
#shelf small{display:none}
#overviewTitle{text-align:center;align-self:end;margin:3vh auto 0}
#overviewTitle h2{font-family:var(--kai);font-size:clamp(40px,5vw,74px);letter-spacing:.22em;text-indent:.22em}
#overviewTitle .kicker{justify-content:center;margin:0 0 15px}
body.all footer{min-height:60svh;background:transparent;align-items:start;border:0;padding:7vh 3vw}
body.all footer>button{display:none}
body.all #shelf{width:min(94vw,1850px);display:grid;grid-template-columns:repeat(5,1fr);gap:1vw}
body.all #shelf button{padding:0;color:#ecd6ad;font-size:clamp(20px,1.85vw,34px);gap:1.8vw}
body.all #shelf small{display:block;font:13px Georgia;letter-spacing:.15em;color:#bea579;margin-top:-1vw}
body.all .thumb,body.all #shelf button[aria-pressed=true] .thumb{width:93%;max-width:36vh;filter:none;box-shadow:0 20px 25px #0009;transform:none}
body.all #shelf button[aria-pressed=true]:after{display:none}
body.all #shelf button:hover .thumb{transform:translateY(-6px) scale(1.06);box-shadow:0 20px 60px #d9ae6430}
#fallback{position:absolute;inset:10%;transform-style:preserve-3d;border-radius:50%}
#fallback>div{position:absolute;inset:0;border-radius:50%;overflow:hidden;backface-visibility:hidden;box-shadow:0 0 0 3px #f1c576,0 0 0 6px #76501f}
#fallback>div:after{content:'';display:block;position:absolute;inset:0;background:linear-gradient(var(--shine,130deg),transparent 10%,#fff1bb46 33%,transparent 48%);mix-blend-mode:screen}
#fallback .back{transform:rotateY(180deg)}
#fallback canvas{display:block;width:100%}
#closeup{position:fixed;inset:0;pointer-events:none;z-index:30}
#focusLabel{position:absolute;top:29px;left:4vw;font:21px var(--serif);letter-spacing:.14em;text-shadow:0 2px 6px #000}
#leave,.zoomBar{position:absolute;pointer-events:auto;backdrop-filter:blur(20px)}
#leave{right:3vw;top:20px}
.zoomBar{bottom:3vh;left:50%;transform:translateX(-50%);display:flex;align-items:center;padding:0 6px}
.zoomBar button{height:32px;padding:0 12px;border-radius:3px}
.zoomBar output{min-width:55px;text-align:center;font:16px Georgia}
.zoomBar button:nth-last-child(-n+2){border-left:1px solid #c3ac784f}
body.focus{overflow:hidden}
body.focus header,body.focus footer,body.focus #story,body.focus #tip,body.focus #setting,body.focus #shadow{visibility:hidden}
body.focus #stage{position:fixed;inset:0;width:100%;height:100%;z-index:10;background:radial-gradient(ellipse,#1e3541,#060e16)}
body.focus #display,body.focus #gallery{position:static;isolation:auto}
dialog{max-width:min(420px,92%);padding:32px;border-radius:15px;background:#11202a;color:#ece3d4;border:1px solid #c7b38c55;box-shadow:0 24px 64px #0007}
dialog::backdrop{background:#050c16cc;backdrop-filter:blur(7px)}
dialog h2{font-size:31px;margin:14px auto}
dialog dl{display:grid;grid-template-columns:auto 1fr;gap:14px;font-size:14px}
dialog dt{color:var(--gold)}
dialog dd{margin:0;color:#d1dadd}
dialog p{font-size:13px;color:var(--muted);margin:23px 0 0;padding-top:16px;border-top:1px solid var(--line)}
#dismiss{position:absolute;top:18px;right:18px;width:36px;height:36px}
#notice{position:fixed;bottom:8%;left:50%;transform:translateX(-50%);border:1px solid var(--line);padding:9px 16px;background:#111d28;border-radius:5px;z-index:40;font-size:13px}
@media(max-width:1060px){
 #gallery{grid-template-columns:54% 46%;padding:10px 2vw}
 #story{margin-left:5%;width:92%}
 #shelf{gap:2.5vw}
 #actions{gap:10px}#actions button{padding:0 14px}
}
@media(max-height:710px) and (min-width:761px){
 :root{--foot:121px;--h:57px;--stage:min(max(310px,100svh - 205px),49vw)}
 #story{padding:6px 0}.heading{margin:8px 0 12px}#text{font-size:13px;line-height:1.8;margin:9px 0 14px}
 #actions button{height:39px}
 .thumb{width:64px}#shelf button{font-size:13px}#tip{font-size:11px}
}
@media(max-width:760px){
 :root{--h:60px;--foot:auto;--stage:min(88vw,47svh,470px)}
 body{display:flex;flex-direction:column}
 header{height:var(--h);gap:12px;padding:0 4vw}.identity{font-size:17px;gap:7px}.logo{width:31px}
 .collectionName{padding-left:12px;font-size:14px;letter-spacing:.09em}
 nav{gap:4px}nav button,#overview{padding:0 3px;min-width:31px}nav button svg{width:19px}
 #overview span{display:none}
 #gallery{display:flex;flex-direction:column;min-height:0;padding:7px 0 14px;gap:18px}
 #story{display:flex;flex-direction:column;align-items:center;width:90%;max-width:485px;margin:0;text-align:center;padding:4px 0}
 .heading{margin:8px 0}h1{font-size:36px}.seal{font-size:12px}
 #verse{font-size:17px;line-height:1.5}#verse br{display:none}
 #text{margin:11px 0 13px;line-height:1.75;font-size:13px;max-width:32em;text-align:left}
 .kicker,#serial{font-size:11px}#tip{font-size:11px}#actions button{height:39px;padding:0 10px;font-size:13px}
 #actions #reset{width:39px}
 footer{gap:0;padding:15px 2vw 20px;margin-top:auto}footer>button{width:26px;height:36px;border:0}
 #shelf{flex:1;gap:0;justify-content:space-around}
 #shelf button{font:11px/1.4 "Microsoft YaHei UI",sans-serif;padding:2px 0;letter-spacing:.02em}
 .thumb{width:min(12vw,74px)}#shelf button[aria-pressed=true] .thumb{box-shadow:0 0 0 2px #091622,0 0 0 3px #cba869}
 body.all footer{padding:4vh 0;margin:auto 0}
 body.all #shelf{grid-template-columns:repeat(2,1fr);gap:26px 0;max-width:95%}
 body.all #shelf button{font:18px var(--serif);letter-spacing:.13em}
 body.all #shelf button:last-child{grid-column:span 2}
 body.all .thumb,body.all #shelf button[aria-pressed=true] .thumb{width:min(37vw,21vh)}
 body.all #shelf small{font-size:10px}
 .zoomBar{bottom:20px;white-space:nowrap}.zoomBar button{padding:0 10px}
}
@media(prefers-reduced-motion:reduce){*{transition:none!important;animation:none!important}}
````

</details>

<details>
<summary><code>m6/medals/gallery.js</code></summary>

````javascript
/* Offline medal showcase. Display interactions use no personal data. */
(() => {
'use strict';
const $=id=>document.getElementById(id);
const book=window.medalBook;
const box=$('stage'), canvas=$('coin');
const reduce=matchMedia('(prefers-reduced-motion: reduce)');
const P=Math.PI, clamp=(x,min,max)=>Math.max(min,Math.min(x,max));
const series=[
    ['peaks','五岳寻踪','28','华夏名胜',['松风过五岳','云起各成峰'],
     '东岳泰山、西岳华山、南岳衡山、北岳恒山、中岳嵩山。五峰从云海中升起，崖边一株松，迎着初升的红日。',[5,1232,10,1234]],
    ['passes','万里双关','39','华夏名胜',['东临渤海，西望祁连','万里长城，双关相望'],
     '从山海关的潮声，到嘉峪关的风沙。长城在两座关楼间蜿蜒，一端落入海浪，一端伸向大漠。',[3,1224,12,1239]],
    ['lakes','雪域明珠','34','华夏名胜',['雪落千峰白','天开三湖青'],
     '纳木错、羊卓雍错、玛旁雍错。三座高原湖泊的蓝与绿，被收进同一片珐琅湖面，飞鹤掠过雪峰的倒影。',[6,1227,13,1239]],
    ['seasons','四季重逢','27','山河壮游',['一城逢四季','岁岁有新枝'],
     '梅花、荷叶、枫红与松雪，在一株树上相逢。记下同一座城的四季，春天和冬天也可以隔着许多年。',[5,1232,10,1239]],
    ['towns','江南六镇','41','华夏名胜',['一棹穿桥影','六镇枕水眠'],
     '周庄、同里、甪直、西塘、乌镇、南浔。粉墙黛瓦沿河铺开，乌篷船划过石桥，水里又多了一座江南。',[6,1224,14,1238]]
];
const pieces=book ? book.pieces : series.map(([key,title,number,group,verse,text,[l,r,t,b]])=>{
    let reverse;
    const item={key,title,number,group,verse,text,
        uv:[(l+r+1)/2508,(t+b+1)/2508,(r-l)/2508,(b-t)/2508],
        reverse(){return reverse ||= window.medalReverse(item,1024)}};
    const image=item.image=new Image();
    image.alt='';image.draggable=false;
    if(window.artwork) image.src=window.artwork[key];
    item.ready=image.decode().then(()=>true,()=>false);
    return item;
});
// Frame each design by its center and diameter while preserving the source file.
function cropFrame(piece,node){
    const [x,y,u,v]=piece.uv;
    const w=1.954*u,h=1.954*v;
    Object.assign(node.style,{position:'absolute',width:100/w+'%',height:100/h+'%',left:100*(.5-x/w)+'%',top:100*(.5-y/h)+'%'});
}
const tiles=book?[]:pieces.map((piece,i)=>{
    const btn=document.createElement('button');
    btn.dataset.medal=piece.key;
    btn.setAttribute('aria-label',piece.title);
    btn.innerHTML='<span class="thumb"><span class="trim"></span></span><span>'+piece.title+'</span><small>NO. '+piece.number+'</small>';
    cropFrame(piece,piece.image);
    btn.querySelector('.trim').append(piece.image);
    btn.addEventListener('click',()=>select(i));
    $('shelf').append(btn);
    return btn;
});
const context=$('mountains').getContext('2d');
function landscape(){
    const w=innerWidth,h=innerHeight;
    let s=396;
    const rnd=()=>((s=Math.imul(s,1664525)+1013904223>>>0)/4294967296);
    const dpr=Math.min(devicePixelRatio,1.75);
    $('mountains').width=w*dpr;$('mountains').height=h*dpr;
    context.setTransform(dpr,0,0,dpr,0,0);
    const ground=Math.max(.78,1-Math.min(210,h*.21)/h);
    const ridge=(level,shade,line)=>{
        const points=[[0,0]];
        function divide(a,b,y,z,n){
            if(!n){points.push([b,z]);return}
            const m=(a+b)/2,hh=(y+z)/2+(rnd()-.5)*Math.pow(b-a,.61);
            divide(a,m,y,hh,n-1);divide(m,b,hh,z,n-1);
        }
        divide(0,1,0,0,11);
        const coords=points.map(([p,v])=>{
            let side=Math.pow(Math.abs(p-.5)*2,1.7);
            let yy=ground-.10+.038*level-side*(.145+Math.sin(p*43+level)*.046)
                 +v*.32+Math.sin(p*18+level*.3)*.026;
            return [p*w,Math.max(h*.41,yy*h)];
        });
        context.beginPath();
        context.moveTo(0,h);
        for(const [x,y] of coords)context.lineTo(x,y);
        context.lineTo(w,h);context.fillStyle=shade;context.fill();
        context.lineWidth=.85;context.strokeStyle=line;context.stroke();
        // Fine engraved lines below the ridge.
        context.lineWidth=.5;
        for(let k=0;k<28;k++){
            context.beginPath();
            for(let i=0;i<coords.length;i+=2){
                const [x,y]=coords[i];
                const px=x+(Math.sin(x*.026)*.73-1)*k*.58;
                const py=y+k*(1.1+Math.sin(x/w*42)*.46)+k*k*.017;
                context.lineTo(px,py);
            }
            context.strokeStyle='rgba(149,179,173,'+(.034-k*.0012)+')';context.stroke();
        }
    };
    ridge(0,'#233a422d','#ad946e30');
    ridge(1,'#11212de8','#82999942');
    ridge(2,'#0c1c27ec','#97856936');
    ridge(3,'#09141fef','#ced1c826');
    for(let i=0;i<14000;i++){
        context.fillStyle=i%2?'#edd5a20c':'#02090d30';
        context.fillRect(rnd()*w,rnd()*h,.85,.85);
    }
}
function status(text){
    $('notice').textContent=text;$('notice').hidden=false;
    clearTimeout(status.t); status.t=setTimeout(()=>$('notice').hidden=true,3400);
}
let render,selected=0, ticket=0, width=0,height=0, frame=0;
let focus=false, overview=!!book,prevT=0,autoTurn=false;
const still={rx:0,ry:0,lx:0,ly:0,dx:0,dy:0,z:1};
const cur={...still},goal={...still};
const reduced=()=>reduce.matches;
function fallback(){
    canvas.hidden=true;
    const node=$('fallback');node.hidden=false;
    let last;
    return ({design,rx,ry,lx,ly,w,h,diameter,dx,dy})=>{
        if(last!==design){
            last=design;
            const face=document.createElement('div'),back=document.createElement('div');
            back.className='back';
            const front=design.image.cloneNode();
            if(book)front.style.cssText="width:100%;height:100%;display:block";
            face.append(front);
            back.append(design.reverse());
            node.replaceChildren(face,back);
        }
        Object.assign(node.style,{width:diameter+'px',height:diameter+'px',left:(w-diameter)*.5+dx+'px',
            top:(h-diameter)*.5+dy+'px',
            transform:'perspective('+diameter*3.3+'px) rotateX('+(-rx)+'rad) rotateY('+ry+'rad)'});
        node.style.setProperty('--shine',(170+lx*44+ly*18)+'deg');
        for(const child of node.children){
            child.style.filter='saturate(.9) hue-rotate(6deg)';
            child.style.boxShadow='0 0 0 3px #e2c28b,'+(-10*Math.sin(ry))+'px 3px 0 6px #856337';
        }
    };
}
function init(){
    try{render=window.createMetal(canvas)}
    catch(error){console.warn('无法启用金属着色器',error)}
    if(!render){render=fallback();box.dataset.render='basic'}
    else box.dataset.render='webgl2';
}
canvas.addEventListener('webglcontextlost',ev=>{
    ev.preventDefault();render=fallback();box.dataset.render='basic';schedule();
});
canvas.addEventListener('webglcontextrestored',()=>{
    canvas.hidden=false;$('fallback').hidden=true;init();schedule();
});
function size(){
    const rect=box.getBoundingClientRect();
    width=rect.width;height=rect.height;
}
function baseSize(){
    return Math.min(width,height)*(focus ? .83:.794);
}
function boundPan(){
    const max=baseSize()*goal.z/2;
    goal.dx=clamp(goal.dx,-Math.max(0,max-width*.42),Math.max(0,max-width*.42));
    goal.dy=clamp(goal.dy,-Math.max(0,max-height*.42),Math.max(0,max-height*.42));
}
function schedule(){
    if(!frame&&!overview)frame=requestAnimationFrame(draw);
}
function draw(now){
    frame=0;
    if(overview||box.dataset.ready!=='true'||!width||!height)return;
    let dt=clamp(now-prevT,9,40);
    prevT=now;
    let moving=false;
    for(const key of Object.keys(cur)){
        let delta=goal[key]-cur[key], angle=key==='ry'||key==='rx';
        const eps=key==='dx'||key==='dy' ? .25 : angle ? .001:.002;
        if(Math.abs(delta)<eps||reduced())cur[key]=goal[key];
        else{
            let factor=1-Math.exp(-dt/(drag.size?22:(autoTurn&&angle?112:64)));
            cur[key]+=delta*factor;moving=true;
        }
    }
    // Redraw during motion, then render one frame with a dense mesh when motion stops.
    const d=baseSize()*cur.z;
    render({...cur,w:width,h:height,diameter:d,design:pieces[selected],moving});
    const a=Math.abs(Math.cos(cur.ry));
    $('shadow').style.transform='scaleX('+(a*.65+.35)+')';
    if(moving)schedule();else autoTurn=false;
}
function updateFace(){
    const back=Math.cos(goal.ry)<0;
    $('flip').setAttribute('aria-pressed',String(back));
    $('flip').querySelector('span').textContent=back?'翻回正面':'翻看背面';
    box.setAttribute('aria-label',pieces[selected].title+(back?'背面':'正面')+'，拖动旋转，点击翻面');
}
function flip(){
    if(overview)return;
    goal.ry=Math.round(goal.ry/P)*P+P;
    goal.rx=goal.dx=goal.dy=goal.lx=goal.ly=0;
    autoTurn=true;
    updateFace();schedule();
}
function reset(){
    Object.assign(goal,still);
    goal.ry=TAUround(cur.ry);
    autoTurn=true;updateFace();updateZoom();schedule();
}
function TAUround(angle){return Math.round(angle/(2*P))*2*P}
function updateZoom(){
    $('percent').textContent=Math.round(goal.z*100)+'%';
    $('less').disabled=goal.z<=1.001;$('more').disabled=goal.z>=2.995;
}
function magnify(z,x=0,y=0){
    z=clamp(z,1,3);
    goal.dx=x+(goal.dx-x)*(z/goal.z);
    goal.dy=y+(goal.dy-y)*(z/goal.z);
    goal.z=z;boundPan();updateZoom();schedule();
}
// Leave wheel events free in normal detail view so users can scroll to visits while hovering over the medal.
function zoomWheel(e){
    if(e.ctrlKey||e.metaKey)return;
    e.preventDefault();
    magnify(goal.z*Math.exp(-clamp(e.deltaY,-150,150)*.00185),e.clientX-width/2,e.clientY-height/2);
}
function detail(on,z=1){
    focus=on;
    document.body.classList.toggle('focus',on);
    if(on)box.addEventListener('wheel',zoomWheel,{passive:false});
    else box.removeEventListener('wheel',zoomWheel);
    document.querySelector('header').inert=on&&!book;
    $('story').inert=document.querySelector('footer').inert=on;
    $('closeup').hidden=!on;
    $('zoom').setAttribute('aria-pressed',String(on));
    size();goal.dx=goal.dy=0;
    goal.z=z;
    updateZoom();schedule();
    if(on)box.focus({preventScroll:true});
    else $('zoom').focus({preventScroll:true});
}
function showAll(on){
    if(book){
        if(on&&focus)detail(false);
        overview=on;
        if(on){ticket++;book.home()}
        return;
    }
    overview=on;document.body.classList.toggle('all',on);
    $('gallery').hidden=on;$('overviewTitle').hidden=!on;
    $('overview').setAttribute('aria-pressed',String(on));
    $('overview').querySelector('span').textContent=on?'单章鉴赏':'五章总览';
    $('overview').setAttribute('aria-label',on?'单章鉴赏':'五章总览');
    $('overview').querySelector('use').setAttribute('href',on?'#back':'#collection');
    if(!on){size();schedule()}
}
async function select(index){
    const token=++ticket,previous=selected;
    if(overview){showAll(false);if(!book)window.scrollTo(0,0)}
    const id=(index+pieces.length)%pieces.length,piece=pieces[id];
    const ok=await (book?book.load(piece):piece.ready);
    if(token!==ticket)return;
    if(!ok){if(book)showAll(true);status('纹样读取失败，请检查本机奖章文件。');return}
    selected=id;
    if(book)book.enter(piece);
    $('title').textContent=piece.title;
    $('focusLabel').textContent=piece.title;
    $('category').textContent=piece.group;
    $('serial').textContent='NO. '+piece.number;
    $('verse').innerHTML=piece.verse.join(piece.verse[0].includes('，')?'。<br>':'，<br>')+'。';
    $('text').textContent=piece.text;
    tiles.forEach((t,i)=>t.setAttribute('aria-pressed',String(i===id)));
    Object.assign(goal,still);Object.assign(cur,still);
    if(!reduced()){
        cur.ry=previous<=id?-.41:.41;cur.rx=-.09;cur.lx=-.9;
        if(!focus)$('story').animate([{opacity:.72,transform:'translateY(5px)'},{opacity:1,transform:'none'}],{duration:300});
    }
    autoTurn=true;
    updateFace();updateZoom();size();box.dataset.ready='true';schedule();
}
// Share pointer state across pinch zoom, drag rotation and panning while zoomed in.
const drag=new Map();
let pinch=null, press=null, mouseUpAt=0;
function measureTouch(){
    const [a,b]=[...drag.values()];
    return {span:Math.max(Math.hypot(a.x-b.x,a.y-b.y),10),x:(a.x+b.x)/2,y:(a.y+b.y)/2};
}
function startPress(point){
    press={...point,rx:goal.rx,ry:goal.ry,dx:goal.dx,dy:goal.dy,moved:false};
}
box.addEventListener('pointerdown',e=>{
    if(e.button!==0||drag.size>=(focus?2:1))return;
    box.setPointerCapture(e.pointerId);
    drag.set(e.pointerId,{x:e.clientX,y:e.clientY});
    autoTurn=false;
    if(drag.size===2){
        pinch={...measureTouch(),z:goal.z};
        press.moved=true;
    }else startPress(drag.get(e.pointerId));
});
box.addEventListener('pointermove',e=>{
    const b=box.getBoundingClientRect();
    let u=clamp((e.clientX-b.left-width/2)/(.44*width),-1,1);
    let v=clamp((e.clientY-b.top-height/2)/(.44*height),-1,1);
    if(!drag.size){
        if(!reduced()&&e.pointerType==='mouse'&&performance.now()-mouseUpAt>380){
            goal.lx=u;goal.ly=-v;
            if(!focus&&Math.abs(Math.sin(goal.ry))<.21&&Math.abs(goal.rx)<.18&&!autoTurn){
                goal.ry=Math.round(goal.ry/P)*P+u*.16;
                goal.rx=v*.135;
            }
            schedule();
        }
        return;
    }
    if(!drag.has(e.pointerId)||!press)return;
    drag.set(e.pointerId,{x:e.clientX,y:e.clientY});
    if(pinch&&drag.size===2){
        const point=measureTouch();
        magnify(pinch.z*point.span/pinch.span,point.x-width/2,point.y-height/2);
        return;
    }
    const x=e.clientX-press.x,y=e.clientY-press.y;
    if(!press.moved&&Math.hypot(x,y)<4)return;
    press.moved=true;
    if(focus&&goal.z>1.07){
        goal.dx=press.dx+x;goal.dy=press.dy+y;boundPan();
    }else{
        goal.ry=press.ry+x*P/baseSize();
        goal.rx=clamp(press.rx+y*2.7/baseSize(),-1.25,1.25);
        goal.lx=u*.72;goal.ly=-v*.72;
        updateFace();
    }
    schedule();
});
function end(e){
    if(!drag.delete(e.pointerId))return;
    mouseUpAt=performance.now();
    if(drag.size){
        pinch=null;startPress([...drag.values()][0]);press.moved=true;
    }else{
        if(press&&!press.moved&&e.type==='pointerup')flip();
        else if(Math.abs(Math.cos(goal.ry))<.13){
            goal.ry=Math.round(goal.ry/P)*P;goal.rx=0;updateFace();schedule();
        }
        press=pinch=null;
    }
}
for(const name of ['pointerup','pointercancel','lostpointercapture'])box.addEventListener(name,end);
box.addEventListener('pointerleave',()=>{
    if(drag.size)return;
    goal.lx=goal.ly=0;
    if(Math.abs(Math.sin(goal.ry))<.21&&Math.abs(goal.rx)<.18){
        goal.ry=Math.round(goal.ry/P)*P;goal.rx=0;
    }
    schedule();
});
$('flip').onclick=$('focusFlip').onclick=flip;
$('reset').onclick=$('focusReset').onclick=reset;
$('zoom').onclick=()=>detail(true);
$('leave').onclick=()=>detail(false);
$('more').onclick=()=>magnify(goal.z+.25);
$('less').onclick=()=>magnify(goal.z-.25);
function stepPiece(step){
    const i=book?book.adjacent(selected,step):selected+step;
    if(i!==selected)select(i);
}
$('next').onclick=()=>stepPiece(1);
$('prev').onclick=()=>stepPiece(-1);
$('overview').onclick=()=>showAll(!overview);
$('guide').onclick=()=>$('helpBox').showModal();
$('dismiss').onclick=()=>$('helpBox').close();
$('helpBox').addEventListener('click',e=>{
    if(e.target!==$('helpBox'))return;
    const r=e.target.getBoundingClientRect();
    if(e.clientX<r.left||e.clientX>r.right||e.clientY<r.top||e.clientY>r.bottom)e.target.close();
});
$('fullscreen').onclick=async()=>{
    try{
        if(document.fullscreenElement)await document.exitFullscreen();
        else await document.documentElement.requestFullscreen();
    }catch{status('此窗口未提供全屏，请试试 F11')}
};
document.addEventListener('fullscreenchange',()=>{
    const full=!!document.fullscreenElement;
    $('fullscreen').querySelector('use').setAttribute('href',full?'#shrink':'#expand');
    $('fullscreen').setAttribute('aria-label',$('fullscreen').title=full?'退出全屏':'全屏欣赏');
});
document.addEventListener('keydown',e=>{
    if(e.ctrlKey||e.metaKey||e.altKey||document.querySelector('dialog[open]')||e.target.tagName==='SELECT')return;
    if(book&&overview){
        if(e.key==='Escape')parent.AtlasMedals.close();
        return;
    }
    if(e.key==='Escape'){
        if(focus)detail(false);
        else if(book)showAll(true);
        else if(overview)showAll(false);
        else reset();
    }else if(e.key==='ArrowLeft'||e.key==='ArrowRight'){
        e.preventDefault();stepPiece(e.key==='ArrowLeft'?-1:1);
    }else if(!overview){
        if(e.key.toLowerCase()==='r')reset();
        else if((e.key===' '||e.key==='Enter')&&e.target===box){e.preventDefault();flip()}
        else if(e.key==='+'||e.key==='=')focus?magnify(goal.z+.25):detail(true);
        else if(e.key==='-'&&focus)goal.z<=1?detail(false):magnify(goal.z-.25);
    }
});
let timer;
new ResizeObserver(()=>{size();boundPan();schedule()}).observe(box);
window.addEventListener('resize',()=>{clearTimeout(timer);timer=setTimeout(landscape,120)});
landscape();
if(book){
    book.start(i=>{if(!render)init();select(i)},()=>showAll(true));
}else{init();select(0)}
})();
````

</details>

<details>
<summary><code>m6/medals/index.html</code></summary>

````html
<!doctype html>
<html lang="zh-CN">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<meta http-equiv="Content-Security-Policy" content="default-src 'none'; img-src 'self' data:; font-src 'self'; script-src 'self'; style-src 'self' 'unsafe-inline'; connect-src 'none'; base-uri 'none'; form-action 'none'">
<title>山河印记 · 五枚样章 | 山河拾光</title>
<link rel="stylesheet" href="gallery.css">
</head>
<body>
<svg id="defs" xmlns="http://www.w3.org/2000/svg" aria-hidden="true">
<symbol id="peak" viewBox="0 0 52 40"><g fill="none" stroke="currentColor" stroke-linejoin="round" stroke-linecap="round" stroke-width="1.65">
<circle cx="35" cy="9.4" r="5" fill="currentColor" stroke="none"/>
<path d="M2 30 14 14l3 4L24 5l8 15 5-6 13 16M7.5 30 16 20l2.2 3L24 13l4.3 10.5 2.6-1.5L36 30M12 34q7 2 14 0t13 0m-20 4q6 1 12-.5"/>
</g></symbol>
<symbol id="expand" viewBox="0 0 24 24"><path d="M9 4H4v5m11-5h5v5M4 15v5h5m11-5v5h-5"/></symbol>
<symbol id="shrink" viewBox="0 0 24 24"><path d="M4 9h5V4m6 0v5h5M4 15h5v5m6 0v-5h5"/></symbol>
<symbol id="collection" viewBox="0 0 24 24"><rect x="4" y="4" width="6" height="6" rx="1"/><rect x="14" y="4" width="6" height="6" rx="1"/><rect x="4" y="14" width="6" height="6" rx="1"/><rect x="14" y="14" width="6" height="6" rx="1"/></symbol>
<symbol id="rotate" viewBox="0 0 24 24"><ellipse cx="12" cy="12" rx="5.9" ry="9.3"/><path d="M3 9.7c-5.5 6 18 7.1 19 1.9 0-.7-.4-1.3-1.3-1.8M3.5 7.3l.2 3.2L.9 10"/></symbol>
<symbol id="zoomIn" viewBox="0 0 24 24"><circle cx="10.3" cy="10.4" r="6.8"/><path d="m15.4 15.4 5.5 5.5M10.3 7.5v5.8m-2.9-2.9h5.8"/></symbol>
<symbol id="home" viewBox="0 0 24 24"><path d="M4 4v5h5M4 9a8.4 8.4 0 1 1 .9 8.5"/></symbol>
<symbol id="back" viewBox="0 0 24 24"><path d="M15 5l-7 7 7 7"/></symbol>
<symbol id="close" viewBox="0 0 24 24"><path d="m6 6 12 12M6 18 18 6"/></symbol>
<symbol id="help" viewBox="0 0 24 24"><circle cx="12" cy="12" r="9.2"/><path d="M9 9a3 3 0 0 1 6 0c0 2.2-3 2.2-3 4.5m0 3h.01"/></symbol>
<symbol id="drag" viewBox="0 0 24 24"><rect x="5.5" y="2" width="13" height="20" rx="6.5"/><path d="M12 6v4"/></symbol>
</svg>
<div id="landscape" aria-hidden="true"><canvas id="mountains"></canvas></div>
<header>
 <div class="identity"><svg class="logo"><use href="#peak"/></svg>山河拾光</div>
 <div class="collectionName">山河印记</div>
 <nav>
  <button id="overview" aria-pressed="false"><svg><use href="#collection"/></svg><span>五章总览</span></button>
  <button id="guide" title="操作说明" aria-label="操作说明"><svg><use href="#help"/></svg></button>
  <button id="fullscreen" title="全屏欣赏" aria-label="全屏欣赏"><svg><use href="#expand"/></svg></button>
 </nav>
</header>
<main id="gallery">
 <section id="display">
  <div id="setting" aria-hidden="true"><i></i><i></i><i></i><i></i></div>
  <div id="shadow"></div>
  <div id="stage" role="button" tabindex="0" aria-label="五岳寻踪奖章，拖动旋转，点击翻面" aria-describedby="tip">
   <canvas id="coin"></canvas><div id="fallback" hidden></div>
  </div>
  <p id="tip"><svg><use href="#drag"/></svg><span>拖动旋转　·　轻点翻面</span></p>
 </section>
 <section id="story" aria-live="polite">
  <div class="kicker"><span id="category"></span><i></i><span id="serial"></span></div>
  <div class="heading"><h1 id="title">五岳寻踪</h1><span class="seal" aria-hidden="true">山河</span></div>
  <div id="verse"></div>
  <p id="text"></p>
  <div id="actions">
   <button id="flip" aria-pressed="false"><svg><use href="#rotate"/></svg><span>翻看背面</span></button>
   <button id="zoom" aria-pressed="false"><svg><use href="#zoomIn"/></svg><span>放大细看</span></button>
   <button id="reset" aria-label="复位" title="复位"><svg><use href="#home"/></svg></button>
  </div>
 </section>
</main>
<section id="overviewTitle" hidden><div class="kicker">山河印记 · 首批样章</div><h2>五章共赏</h2></section>
<footer>
 <button id="prev" aria-label="上一枚" title="上一枚（←）"><svg><use href="#back"/></svg></button>
 <div id="shelf" role="group" aria-label="选择奖章"></div>
 <button id="next" aria-label="下一枚" title="下一枚（→）"><svg><use href="#back"/></svg></button>
</footer>
<div id="closeup" hidden>
 <div id="focusLabel"></div>
 <button id="leave"><svg><use href="#close"/></svg>退出细看</button>
 <div class="zoomBar"><button id="less" aria-label="缩小">−</button><output id="percent">100%</output><button id="more" aria-label="放大">＋</button>
 <button id="focusFlip"><svg><use href="#rotate"/></svg>翻面</button><button id="focusReset">复位</button></div>
</div>
<dialog id="helpBox">
 <button id="dismiss" aria-label="关闭"><svg><use href="#close"/></svg></button>
 <div class="kicker">山河印记 · 五枚样章</div><h2>赏章指南</h2>
 <dl>
 <dt>旋转</dt><dd>拖动奖章，左右转动看侧边，上下倾斜看浮雕。</dd>
 <dt>翻面</dt><dd>轻点奖章，或在奖章上按空格键，查看背面铭文。</dd>
 <dt>细看</dt><dd>点「放大细看」后，用滚轮、双指或加减按钮缩放。放大后拖动查看细节，按 Esc 退出细看。</dd>
 <dt>切换</dt><dd>点击下方小章，或按 ← 和 →。按 R 恢复角度。</dd>
 </dl>
 <p>本次展示五枚金色样章。预览与个人相册、成就进度相互独立。</p>
</dialog>
<div id="notice" role="status" hidden></div>
<script src="art.js"></script>
<script src="reverse.js"></script>
<script src="metal.js"></script>
<script src="gallery.js"></script>
</body></html>
````

</details>

<details>
<summary><code>m6/medals/layout.json</code></summary>

````json
{
    "01": ["plate1",21,11,601,609],
    "02": ["plate1",647,11,1227,609],
    "03": ["plate1",21,637,601,1236],
    "04": ["plate1",647,638,1228,1236],
    "05": ["plate2",5,6,614,620],
    "06": ["plate2",631,6,1240,620],
    "07": ["plate2",5,632,614,1245],
    "08": ["plate2",631,632,1242,1245],
    "09": ["plate3",7,9,613,612],
    "10": ["northern",12,12,1221,1226],
    "11": ["plate3",7,634,612,1239],
    "12": ["plate3",633,635,1239,1239],
    "13": ["plate4",9,7,609,613],
    "14": ["plate4",635,8,1235,613],
    "15": ["plate4",7,633,608,1240],
    "16": ["plate4",635,634,1238,1241],
    "17": ["plate5",7,8,609,616],
    "18": ["plate5",633,8,1238,617],
    "19": ["plate5",7,633,609,1239],
    "20": ["plate5",631,633,1238,1238],
    "21": ["plate6",10,10,608,616],
    "22": ["plate6",637,10,1236,616],
    "23": ["plate6",10,636,607,1241],
    "24": ["plate6",635,636,1238,1240],
    "25": ["plate7",6,6,613,613],
    "26": ["plate7",633,5,1240,613],
    "27": ["seasons",5,10,1233,1240],
    "28": ["peaks",5,10,1233,1235],
    "29": ["plate7",6,633,613,1240],
    "30": ["plate7",633,633,1240,1240],
    "31": ["plate8",8,8,609,613],
    "32": ["plate8",636,9,1237,613],
    "33": ["plate8",9,636,609,1240],
    "34": ["lakes",6,13,1228,1240],
    "35": ["plate8",636,636,1237,1240],
    "36": ["plate9",7,8,613,612],
    "37": ["plate9",635,8,1242,612],
    "38": ["plate9",7,636,613,1239],
    "39": ["passes",3,12,1225,1240],
    "40": ["plate9",634,636,1241,1239],
    "41": ["towns",6,14,1225,1239]
}
````

</details>

<details>
<summary><code>m6/medals/metal.js</code></summary>

````javascript
/* Two-sided cast medals. Artwork and reverse inscriptions share a rendering pipeline. */
(() => {
'use strict';
const TAU=2*Math.PI;
const vertex=`#version 300 es
precision highp float;
layout(location=0) in vec3 p;
layout(location=1) in vec3 n;
uniform mat3 orientation;
uniform vec4 crop;
uniform vec2 offset;
uniform vec2 scale;
uniform float side;
uniform sampler2D design;
out vec3 pos;
out vec3 norm;
out vec2 uv;
out float depth;
float metalHeight(vec3 t){
    float gold=smoothstep(-.02,.19,t.r-t.b);
    return dot(t,vec3(.29,.56,.15))*.62 + gold*.38;
}
void main(){
    vec3 a=p, b=n;
    uv=crop.xy+vec2(p.x,-p.y)*crop.zw;
    depth=0.;
    if(side!=0.){
        float r=length(p.xy);
        float bulk=metalHeight(textureLod(design,uv,5.).rgb);
        float layer=metalHeight(textureLod(design,uv,3.).rgb);
        float fine=metalHeight(textureLod(design,uv,1.7).rgb);
        float h=.066*bulk+.025*layer+.011*fine-.044;
        float frame=smoothstep(.84,.938,r);
        depth=(1.-smoothstep(.948,.978,r))*mix(h,.009*(fine-.4),frame);
        if(side<0.) depth*=.5;
        a.z+=depth;
        a.xz*=side;
        b.xz*=side;
    }
    pos=orientation*a;
    norm=orientation*b;
    float w=1.-pos.z*.152;
    gl_Position=vec4(pos.xy*scale+offset*w,-pos.z*.48,w);
}`;
const fragment=`#version 300 es
precision highp float;
uniform sampler2D design;
uniform float side;
uniform vec2 pointer;
uniform mat3 orientation;
in vec3 pos;
in vec3 norm;
in vec2 uv;
in float depth;
out vec4 frag;
float band(float t,float w){return exp(-t*t/(w*w));}
float gleam(vec3 dir,vec3 along,float sharpness){
    return pow(clamp(dot(dir,normalize(along)),0.,1.),sharpness);
}
void main(){
    vec3 v=normalize(vec3(0.,0.,6.58)-pos);
    vec3 normal=normalize(norm);
    vec3 front=texture(design,uv).rgb;
    vec3 gold=vec3(1.,.754,.392);
    vec3 source=normalize(vec3(-.46+pointer.x*.64,.65+pointer.y*.5,1.));
    vec3 light=vec3(.84,.933,1.);
    // Fit the relief at two scales and preserve the mesh silhouette in side view.  拟合两个尺度的图案起伏，保留真正网格的侧视轮廓。
    float metal=1.;
    if(side!=0.){
        metal=smoothstep(-.06,.20,front.r-front.b+.04);
        vec2 d=vec2(.0018,0.);
        vec3 lum=vec3(.27,.55,.18);
        float dx=dot(texture(design,uv+d.xy).rgb-texture(design,uv-d.xy).rgb,lum);
        float dy=dot(texture(design,uv+d.yx).rgb-texture(design,uv-d.yx).rgb,lum);
        vec3 facet=normalize(cross(dFdx(pos),dFdy(pos)));
        vec3 bumps=orientation*vec3(-dx*side,dy,0.);
        normal=normalize(normal*.81+facet*.19+bumps*mix(.30,.57,metal));
    }
    vec3 r=reflect(-v,normal);
    float edge=pow(1.-max(0.,dot(normal,v)),3.);
    float lit=max(dot(normal,source),0.);
    // Light the metal with a softbox, a narrow bright reflection, a dark flag and a right rim light.
    vec3 fill=normalize(vec3(1.,.15,-.3));
    float soft=gleam(r,source,8.);
    float key=gleam(r,source,55.);
    float strip=band(r.x*.87+r.y*.43+.17-pointer.x*.27,.078)*smoothstep(-.15,.64,r.z);
    float dark=band(r.x*.88-r.y*.4-.47,.24);
    float rim=gleam(r,fill,16.)+.65*gleam(r,vec3(-.93,-.52,.08),28.);
    vec3 rgb;
    if(side==0.){
        float span=band(r.y-.29,.40)+.26*band(r.y+.72,.09);
        float brightness=.40+.32*lit+.44*span+.43*soft+.21*edge-.16*dark;
        rgb=gold*brightness+vec3(1.,.91,.68)*(.2*strip+key*.71+rim*.6);
        rgb*=.88+.12*abs(normal.z);
    }else{
        float diffuse=.775+.266*lit-.092*dark+.07*soft;
        float exposed=smoothstep(.0,.53,max(max(front.r,front.g),front.b));
        float fresnel=mix(.14,.54,metal)+edge*.48;
        vec3 tint=mix(vec3(.83,.96,1.),light,metal);
        rgb=front*diffuse*vec3(.912,1.,1.11);
        rgb+=tint*(key*.47+strip*.19+soft*.095+rim*.56)*fresnel*(.17+.83*exposed);
        rgb+=gold*edge*.135;
        rgb+=vec3(.045,.032,.016)*smoothstep(.008,.04,depth);
    }
    // Preserve the pale gold gradient in highlights.
    rgb=min(rgb,vec3(.88))+.12*(1.-exp(-max(rgb-.88,vec3(0.))/.14));
    frag=vec4(rgb,1.);
}`;

function shaderProgram(gl){
    const out=gl.createProgram();
    for(const [type,source] of [[gl.VERTEX_SHADER,vertex],[gl.FRAGMENT_SHADER,fragment]]){
        const s=gl.createShader(type);
        gl.shaderSource(s,source);gl.compileShader(s);
        if(!gl.getShaderParameter(s,gl.COMPILE_STATUS))throw Error(gl.getShaderInfoLog(s));
        gl.attachShader(out,s);gl.deleteShader(s);
    }
    gl.linkProgram(out);
    if(!gl.getProgramParameter(out,gl.LINK_STATUS))throw Error(gl.getProgramInfoLog(out));
    return out;
}
function mesh(gl,rows,count,sample){
    const points=new Float32Array(rows*count*6),indices=new Uint32Array((rows-1)*count*6);
    for(let j=0;j<rows;j++){
        for(let i=0;i<count;i++){
            const a=j*count+i,b=j*count+(i+1)%count;
            points.set(sample(j,TAU*i/count),6*a);
            if(j<rows-1) indices.set([a,a+count,b,b,a+count,b+count],a*6);
        }
    }
    const vao=gl.createVertexArray();
    gl.bindVertexArray(vao);
    gl.bindBuffer(gl.ARRAY_BUFFER,gl.createBuffer());
    gl.bufferData(gl.ARRAY_BUFFER,points,gl.STATIC_DRAW);
    for(let i=0;i<2;i++){
        gl.vertexAttribPointer(i,3,gl.FLOAT,false,24,i*12);
        gl.enableVertexAttribArray(i);
    }
    gl.bindBuffer(gl.ELEMENT_ARRAY_BUFFER,gl.createBuffer());
    gl.bufferData(gl.ELEMENT_ARRAY_BUFFER,indices,gl.STATIC_DRAW);
    return ()=>{gl.bindVertexArray(vao);gl.drawElements(gl.TRIANGLES,indices.length,gl.UNSIGNED_INT,0)};
}
function edgeMesh(gl){
    // Build the rim from a polished bevel, two fine grooves and 192 sets of ridges. Wind triangles from front to back along the edge.
    const profile=[[.976,.080,0,1],[.983,.081,.19,.99],[.990,.079,.62,.8],[.998,.073,.94,.5],
        [1,.067,1,.03],[1,.057,1,0],[.995,.053,.55,-.8],[.995,.049,.78,.5],
        [1,.045,1,.38],[1,.040,1,0,1],[1,-.040,1,0,1],[1,-.045,1,-.38],
        [.995,-.049,.78,-.5],[.995,-.053,.55,.8],[1,-.057,1,0],[1,-.067,1,-.03],
        [.998,-.073,.94,-.5],[.990,-.079,.62,-.8],[.983,-.081,.19,-.99],[.976,-.080,0,-1]];
    return mesh(gl,profile.length,192*8,(i,a)=>{
        const [r,z,out,up,reed=0]=profile[i],x=Math.cos(a),y=Math.sin(a);
        const k=r-.0038*reed*(1+Math.cos(192*a)),s=-.73*reed*Math.sin(192*a);
        return [x*k,y*k,z,x*out-y*s,y*out+x*s,up];
    });
}
function createMetal(canvas){
    const gl=canvas.getContext('webgl2',{antialias:true,alpha:true,depth:true,preserveDrawingBuffer:true,powerPreference:'low-power'});
    if(!gl) return null;
    const program=shaderProgram(gl),u={};
    gl.useProgram(program);
    for(const key of ['design','scale','offset','side','orientation','crop','pointer'])
        u[key]=gl.getUniformLocation(program,key);
    gl.enable(gl.DEPTH_TEST);gl.enable(gl.CULL_FACE);
    gl.clearColor(0,0,0,0);
    const disk=(rows,cols)=>mesh(gl,rows+1,cols,(i,a)=>{
        const r=.977*i/rows;return [r*Math.cos(a),r*Math.sin(a),.08,0,0,1];
    });
    const high=disk(180,512),low=disk(83,256),edge=edgeMesh(gl);
    const aniso=gl.getExtension('EXT_texture_filter_anisotropic');
    const textures=new Map();
    function texture(image){
        if(!textures.has(image)){
            const t=gl.createTexture();
            gl.bindTexture(gl.TEXTURE_2D,t);
            gl.texImage2D(gl.TEXTURE_2D,0,gl.RGBA,gl.RGBA,gl.UNSIGNED_BYTE,image);
            gl.generateMipmap(gl.TEXTURE_2D);
            gl.texParameteri(gl.TEXTURE_2D,gl.TEXTURE_WRAP_S,gl.CLAMP_TO_EDGE);
            gl.texParameteri(gl.TEXTURE_2D,gl.TEXTURE_WRAP_T,gl.CLAMP_TO_EDGE);
            gl.texParameteri(gl.TEXTURE_2D,gl.TEXTURE_MIN_FILTER,gl.LINEAR_MIPMAP_LINEAR);
            if(aniso)gl.texParameterf(gl.TEXTURE_2D,aniso.TEXTURE_MAX_ANISOTROPY_EXT,Math.min(4,gl.getParameter(aniso.MAX_TEXTURE_MAX_ANISOTROPY_EXT)));
            textures.set(image,t);
            if(textures.size>6){
                const old=textures.keys().next().value;
                gl.deleteTexture(textures.get(old));
                textures.delete(old);
            }
        }
        gl.bindTexture(gl.TEXTURE_2D,textures.get(image));
    }
    return function draw({w,h,diameter,dx,dy,rx,ry,lx,ly,design,moving}){
        const dpr=Math.min(moving?1.1:Math.max(1.6,window.devicePixelRatio), (moving?1060:2304)/Math.max(w,h));
        let cw=Math.round(w*dpr),ch=Math.round(h*dpr);
        if(canvas.width!==cw||canvas.height!==ch){canvas.width=cw;canvas.height=ch}
        gl.viewport(0,0,cw,ch);
        gl.clear(gl.COLOR_BUFFER_BIT|gl.DEPTH_BUFFER_BIT);
        gl.uniform2f(u.scale,diameter/w,diameter/h);
        gl.uniform2f(u.offset,2*dx/w,-2*dy/h);
        gl.uniform2f(u.pointer,lx,ly);
        const a=Math.sin(rx),b=Math.cos(rx),c=Math.sin(ry),d=Math.cos(ry);
        gl.uniformMatrix3fv(u.orientation,false,[d,a*c,-b*c,0,b,a,c,-a*d,b*d]);
        const face=(s,src,box)=>{
            texture(src);gl.uniform1f(u.side,s);gl.uniform4fv(u.crop,box);
            (moving?low:high)();
        };
        if(b*d>-.22)face(1,design.image,design.uv);
        if(b*d< .22)face(-1,design.reverse(),[.5,.5,.5,.5]);
        gl.uniform1f(u.side,0);edge();
    };
}
window.createMetal=createMetal;
})();
````

</details>

<details>
<summary><code>m6/medals/reverse.js</code></summary>

````javascript
/* Build reverse relief from grayscale heights, then sample slopes at two scales for polished bevels and stamped shadows. */
(() => {
  'use strict';
  const TAU = 2 * Math.PI;
  const ink = h => 'rgb(' + [h, h, h] + ')';
  const song = '"STSong","SimSun","Songti SC",serif';
  const kai = '"STKaiti","KaiTi","Kaiti SC",serif';

  function brass(canvas, ctx) {
    const n = canvas.width, src = ctx.getImageData(0, 0, n, n);
    const out = src.data;
    const h = new Uint8Array(n * n);
    for (let i = 0; i < h.length; i++) h[i] = out[i * 4];
    const near = Math.max(1, Math.round(n / 810));
    const far = near * 3;
    let seed = 10529;
    const grain = () => ((seed = (Math.imul(seed, 1664525) + 1013904223) >>> 0) / 4294967296) - .5;
    for (let y = far; y < n - far; y++) {
      const v = (y / n - .5) * 2;
      const brush = grain() * 3.5;
      for (let x = far; x < n - far; x++) {
        const u = (x / n - .5) * 2;
        const i = x + y * n;
        const level = h[i];
        const dx = h[i + near] - h[i - near] + .35 * (h[i + far] - h[i - far]);
        const dy = h[i + near * n] - h[i - near * n] + .35 * (h[i + far * n] - h[i - far * n]);
        const ao = Math.max(0, (h[i - far] + h[i + far] + h[i + far * n] + h[i - far * n]) / 4 - level);
        const edge = (dx * .64 + dy) / Math.sqrt(1750 + dx * dx + dy * dy);
        const l = .83 * u + .55 * v;
        const r2 = u * u + v * v;
        const gleam = (1 / (1 + 26 * (l + .32) ** 2) + .6 / (1 + 64 * (l - .58) ** 2));
        const roughness = grain() * (level < 110 ? 21 : 10) + brush;
        const shine = edge > 0 ? edge * edge * edge : 0;
        const lit = level * (.93 - .10 * r2 + gleam * .32 - v * .1) +
          edge * 89 + shine * shine * 14 - ao * .87 + roughness;
        const hot = Math.max(0, lit - 196);
        out[i * 4] = lit * 1.17 + 8;
        out[i * 4 + 1] = lit * .86 - 4 + hot * .28;
        out[i * 4 + 2] = lit * .49 - 8 + hot * .82;
      }
    }
    ctx.putImageData(src, 0, 0);
  }

  window.medalReverse = function medalReverse({title, number, verse}, size = 1024) {
    const canvas = document.createElement('canvas');
    canvas.width = canvas.height = size;
    const c = canvas.getContext('2d', {alpha:false, willReadFrequently:true});
    c.translate(size / 2, size / 2);
    c.scale(size / 1024, size / 1024);
    c.fillStyle = ink(119);
    c.fillRect(-512, -512, 1024, 1024);

    function path(d, level, width = 0) {
      const p = new Path2D(d);
      if (width) {
        c.lineWidth = width;
        c.strokeStyle = ink(level);
        c.stroke(p);
      } else {
        c.fillStyle = ink(level);
        c.fill(p);
      }
    }
    function circle(x, y, r, level) {
      c.beginPath();
      c.arc(x, y, r, 0, TAU);
      c.fillStyle = ink(level);
      c.fill();
    }
    function lettering(str, y, px, spacing, family, height, weight = 500) {
      const chars = [...str];
      c.save();
      c.font = weight + ' ' + px + 'px ' + family;
      c.textAlign = 'center';
      c.textBaseline = 'middle';
      c.lineJoin = 'round';
      chars.forEach((ch, i) => {
        const x = (i - (chars.length - 1) / 2) * spacing;
        c.lineWidth = px * .073;
        c.strokeStyle = ink(49);
        c.strokeText(ch, x, y);
        c.strokeStyle = c.fillStyle = ink(height);
        c.lineWidth = px * .021;
        c.strokeText(ch, x, y);
        c.fillText(ch, x, y);
      });
      c.restore();
    }
    // Concentric raised bands, fretwork and beads.
    for (const [r, value] of [[505,214],[497,86],[491,158],[485,206],[480,62],
      [439,194],[435,86],[430,150],[425,61],[406,197],[402,66],[398,145],[395,95]]) {
      circle(0, 0, r, value);
    }
    for (let i = 0; i < 56; i++) {
      c.save();
      c.rotate(i * TAU / 56);
      path('M-26 -446H11V-461H2V-454H-11V-472H25V-446', 174, 5);
      c.restore();
    }
    for (let i = 0; i < 168; i++) {
      c.save();
      c.rotate(i * TAU / 168);
      circle(0, -415.5, 5.3, 153);
      circle(0, -415.5, 3.6, 193);
      c.restore();
    }
    // Fine guilloche engraving in the background.
    c.save();
    const thread = new Path2D('M0 -25C-54 -172 80 -259 0 -394');
    const fade = c.createRadialGradient(0, 0, 32, 0, 0, 164);
    fade.addColorStop(0, ink(95));
    fade.addColorStop(1, ink(77));
    c.strokeStyle = fade;
    c.lineWidth = 1.35;
    for (let i = 0; i < 232; i++) {
      c.rotate(TAU / 232);
      c.stroke(thread);
    }
    c.restore();
    // Sun, peaks and ripples. Emboss the light and shadow faces at different heights.
    circle(0,-301,40,45);
    circle(0,-301,37,208);
    circle(0,-301,32,178);
    for (const dir of [-1, 1]) {
      c.save();
      c.scale(dir,1);
      for (let i = 0; i < 12; i++) {
        c.save();
        c.translate(0,-301);
        c.rotate(-.36 + i * .109);
        path('M46 0L' + (i % 2 ? 77 : 105) + ' 0', 164, 2);
        c.restore();
      }
      path('M41 -231H183Q202 -231 203 -243Q204 -254 188 -254Q180 -271 160 -263Q142 -292 118 -271Q98 -266 110 -255H65',164,4);
      path('M145 -259Q143 -275 127 -267Q113 -257 132 -251H156Q166 -251 166 -243H90',159,3);
      c.restore();
    }
    path('M-308 -179L-223 -218L-192 -197L-151 -242L-111 -213L-58 -264L11 -207L96 -257L150 -213L180 -234L232 -201L260 -209L308 -179Z',130);
    path('M-308 -179L-237 -210L-210 -200L-140 -232L-92 -213L-20 -264L0 -284L29 -245L41 -244L82 -216L137 -237L185 -204L220 -213L308 -179Z',56);
    path('M-284 -179L-236 -204L-216 -197L-240 -186L-229 -191L-236 -179ZM-234 -179L-140 -225L-160 -197L-137 -209L-157 -179ZM-114 -179L-69 -217L-79 -204L-6 -267L-26 -228L-16 -232L-47 -191L-16 -212L-37 -179ZM64 -179L134 -230L120 -209L131 -214L110 -184ZM161 -179L216 -207L206 -194L214 -199L196 -179Z',189);
    path('M5 -269L36 -227L25 -233L62 -197L39 -207L58 -179H8L-7 -196L11 -192L-3 -213L10 -208L-10 -242L10 -225Z M-124 -214L-107 -194L-135 -179H-146ZM151 -220L176 -201L146 -186Z',143);
    path('M-284 -179H284 M-199 -171H-30 M12 -171H157 M-130 -164H89',179,3);
    lettering(title,-67,139,158,kai,210,700);
    for (const dir of [-1,1]) {
      c.save();
      c.scale(dir,1);
      path('M22 33H221L186 36H44ZM26 32L65 23L37 32Z',180);
      path('M1 19L17 33L1 47',200,4);
      c.restore();
    }
    circle(0,33,5,200);
    const lines = Array.isArray(verse) ? verse : [verse];
    lines.slice(0,2).forEach((line,i) => {
      const content = String(line || '').replace(/[，。；、？！\s]+$/u, '');
      const step = Math.min(58, 566 / Math.max(1, [...content].length));
      lettering(content, 95 + 66 * i, Math.min(48,step*.93),step,song,191,600);
    });
    // Lone boat, ripples and volume number.
    path('M-79 234Q-3 252 74 226Q63 245 46 251H-51ZM-33 238Q-32 208 -16 208H21Q41 208 44 235Q3 245 -33 238Z',175);
    path('M-24 238Q-24 216 -14 216Q-4 216 -4 240ZM9 238Q8 226 4 217H22Q32 218 34 234Z',66);
    path('M18 214L25 238M-14 212V236',144,3);
    path('M-98 212L-23 251 M-140 258H97 M-94 265H30 M-40 272H68',172,3);
    for (const dir of [-1,1]) {
      c.save();
      c.scale(dir,1);
      path('M110 244Q147 238 194 215L235 211L292 185Q235 235 110 244Z',133);
      path('M102 248H262M121 256H223M156 264H194',175,2.5);
      c.restore();
    }
    lettering('山河拾光',319,34,47,song,194,600);
    lettering(String(number).padStart(2,'0'),-365,27,23,'Georgia,serif',197,600);
    for (const dir of [-1,1]) {
      c.save();
      c.scale(dir,1);
      path('M38 -365Q110 -359 181 -319Q105 -351 38 -359ZM101 319L195 293L129 318ZM105 327L177 309L123 329Z',188);
      c.restore();
    }
    brass(canvas,c);
    return canvas;
  };
})();
````

</details>
