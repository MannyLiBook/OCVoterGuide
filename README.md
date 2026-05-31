[OC_2026_Voter_Guide_Complete.html](https://github.com/user-attachments/files/28441311/index.html)
# OCVoterGuide
Guide for OC Voters
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Orange County 2026 Primary — Complete Voter Guide / 橙县2026年完整选民指南</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Playfair+Display:wght@400;600&family=Source+Sans+3:wght@300;400;600&display=swap" rel="stylesheet">
<style>
:root{
  --blue-bg:#E6F1FB;--blue-txt:#0C447C;
  --red-bg:#FCEBEB;--red-txt:#791F1F;
  --teal-bg:#E1F5EE;--teal-txt:#085041;
  --amber-bg:#FAEEDA;--amber-txt:#633806;
  --gray-bg:#F1EFE8;--gray-txt:#5F5E5A;
  --green-bg:#EAF3DE;--green-txt:#27500A;
  --purple-bg:#EEEDFE;--purple-txt:#3C3489;
  --page:#FAFAF8;--surface:#fff;--border:#E0DDD6;
  --text:#1A1A18;--text2:#5F5E5A;--text3:#888780;
  --accent:#185FA5;--r:10px;--rs:6px;
}
*{box-sizing:border-box;margin:0;padding:0}
body{font-family:'Source Sans 3',sans-serif;background:var(--page);color:var(--text);font-size:15px;line-height:1.6}

.site-header{background:#1A1A18;color:#fff;padding:1.5rem 2rem 1rem;position:sticky;top:0;z-index:100;box-shadow:0 2px 12px rgba(0,0,0,.25)}
.hdr-row{max-width:1200px;margin:0 auto;display:flex;align-items:flex-start;justify-content:space-between;gap:1rem;flex-wrap:wrap}
.site-title{font-family:'Playfair Display',serif;font-size:21px;font-weight:600;color:#fff;line-height:1.25}
.site-sub{font-size:11px;color:rgba(255,255,255,.55);margin-top:3px;letter-spacing:.06em;text-transform:uppercase}
.lang-wrap{display:flex;gap:6px;padding-top:3px}
.lb{padding:5px 16px;border:1px solid rgba(255,255,255,.25);border-radius:20px;background:transparent;cursor:pointer;font-size:12px;color:rgba(255,255,255,.7);font-family:'Source Sans 3',sans-serif;transition:all .15s}
.lb.active{background:#fff;color:#1A1A18;border-color:#fff;font-weight:600}
.lb:hover:not(.active){background:rgba(255,255,255,.12)}

.race-nav{background:var(--surface);border-bottom:1px solid var(--border);position:sticky;top:80px;z-index:90;overflow-x:auto;-webkit-overflow-scrolling:touch}
.race-nav-inner{max-width:1200px;margin:0 auto;display:flex;padding:0 1.5rem;gap:0}
.rtab{padding:.8rem 1rem;border:none;background:transparent;cursor:pointer;font-size:11px;font-weight:700;color:var(--text2);white-space:nowrap;border-bottom:2.5px solid transparent;font-family:'Source Sans 3',sans-serif;letter-spacing:.06em;text-transform:uppercase;transition:all .15s;flex-shrink:0}
.rtab.active{color:var(--accent);border-bottom-color:var(--accent)}
.rtab:hover:not(.active){color:var(--text)}

.main{max-width:1200px;margin:0 auto;padding:1.5rem 1.5rem 3rem}
.race-panel{display:none}
.race-panel.active{display:block}

.race-intro{background:var(--surface);border:1px solid var(--border);border-radius:var(--r);padding:1rem 1.25rem;margin-bottom:.9rem;font-size:13px;color:var(--text2);line-height:1.65}
.poll-note{background:var(--amber-bg);border:1px solid #F7D8A0;border-radius:var(--rs);padding:.55rem 1rem;margin-bottom:.85rem;font-size:12px;color:var(--amber-txt)}

/* Section header for leading vs. minor candidates */
.section-hdr{font-size:11px;font-weight:700;color:var(--text3);text-transform:uppercase;letter-spacing:.08em;margin:1rem 0 .6rem;padding-bottom:.4rem;border-bottom:1px solid var(--border)}

.cards{display:grid;grid-template-columns:repeat(auto-fill,minmax(255px,1fr));gap:12px;margin-bottom:.5rem}
.cards.minor{grid-template-columns:repeat(auto-fill,minmax(200px,1fr));gap:8px}

.card{background:var(--surface);border:1px solid var(--border);border-radius:var(--r);padding:1rem 1.1rem;display:flex;flex-direction:column;gap:.55rem}
.card.minor-card{padding:.75rem .9rem;gap:.4rem;border-radius:var(--rs);background:var(--page)}

.card-top{display:flex;align-items:center;gap:10px}
.av{width:40px;height:40px;border-radius:50%;display:flex;align-items:center;justify-content:center;font-size:12px;font-weight:700;flex-shrink:0}
.av-D{background:var(--blue-bg);color:var(--blue-txt)}
.av-R{background:var(--red-bg);color:var(--red-txt)}
.av-N{background:var(--teal-bg);color:var(--teal-txt)}
.av-P{background:var(--purple-bg);color:var(--purple-txt)}
.av-G{background:var(--green-bg);color:var(--green-txt)}
.av-L{background:var(--gray-bg);color:var(--gray-txt)}
.av-AI{background:#FEF3C7;color:#92400E}

.cname{font-family:'Playfair Display',serif;font-size:14px;font-weight:600;color:var(--text);line-height:1.2}
.minor-card .cname{font-family:'Source Sans 3',sans-serif;font-size:13px;font-weight:600}
.cdesig{font-size:11px;color:var(--text3);margin-top:1px}
.badges{display:flex;flex-wrap:wrap;gap:3px;margin-top:3px}
.bdg{font-size:10px;font-weight:700;padding:2px 7px;border-radius:10px;letter-spacing:.04em;text-transform:uppercase}
.bdg-D{background:var(--blue-bg);color:var(--blue-txt)}
.bdg-R{background:var(--red-bg);color:var(--red-txt)}
.bdg-N{background:var(--teal-bg);color:var(--teal-txt)}
.bdg-P{background:var(--purple-bg);color:var(--purple-txt)}
.bdg-G{background:var(--green-bg);color:var(--green-txt)}
.bdg-L{background:var(--gray-bg);color:var(--gray-txt)}
.bdg-AI{background:#FEF3C7;color:#92400E}
.bdg-inc{background:var(--amber-bg);color:var(--amber-txt)}

.cs label{font-size:10px;font-weight:700;color:var(--text3);text-transform:uppercase;letter-spacing:.08em;display:block;margin-bottom:2px}
.cs p{font-size:12.5px;color:var(--text2);line-height:1.5}
.iss{list-style:none;display:flex;flex-direction:column;gap:1px}
.iss li{font-size:12.5px;color:var(--text2);padding-left:13px;position:relative;line-height:1.4}
.iss li::before{content:"›";position:absolute;left:0;color:var(--accent);font-weight:700}

.asian{display:flex;align-items:flex-start;gap:6px;font-size:11.5px;line-height:1.4;padding:.5rem .7rem;border-radius:var(--rs);margin-top:auto}
.asian span.ico{flex-shrink:0;font-size:13px}
.asian-yes{background:var(--green-bg);color:var(--green-txt);border:1px solid #C0DD97}
.asian-mod{background:var(--amber-bg);color:var(--amber-txt);border:1px solid #FAC775}
.asian-na{background:var(--gray-bg);color:var(--gray-txt);border:1px solid var(--border)}

.site-footer{background:#1A1A18;color:rgba(255,255,255,.45);text-align:center;padding:1.5rem;font-size:11.5px;line-height:1.7;margin-top:2rem}

@media(max-width:640px){
  .site-title{font-size:17px}
  .cards,.cards.minor{grid-template-columns:1fr}
  .main{padding:1rem .75rem 2rem}
  .race-nav-inner{padding:0 .5rem}
  .rtab{font-size:10px;padding:.7rem .65rem}
}
</style>
</head>
<body>

<header class="site-header">
  <div class="hdr-row">
    <div>
      <div class="site-title" id="t-title">Orange County 2026 Primary — Complete Voter Guide</div>
      <div class="site-sub" id="t-sub">June 2, 2026 · All Certified Statewide &amp; Local Candidates</div>
    </div>
    <div class="lang-wrap">
      <button class="lb active" onclick="setLang('en')">English</button>
      <button class="lb" onclick="setLang('zh')">中文</button>
    </div>
  </div>
</header>

<nav class="race-nav"><div class="race-nav-inner" id="race-tabs"></div></nav>
<main class="main" id="panels"></main>

<footer class="site-footer" id="t-fnote">
  ⓘ All candidates listed are from the official California Secretary of State certified candidate list (March 26, 2026). "Asian immigrant friendly" ratings reflect documented community ties, policy positions, and outreach — not a personal endorsement. Leading candidates have detailed profiles; all other certified candidates are listed with their official ballot designation. Polling data as of late May 2026. California top-two primary: top 2 vote-getters advance to November regardless of party. Primary: June 2, 2026.
  <br><br>Sources: CA Secretary of State Certified List · CalMatters 2026 Voter Guide · OC Vote (ocvote.gov) · Ballotpedia · LAist · Voice of OC
</footer>

<script>
let cur = 'en';
const ui = {
  en:{title:'Orange County 2026 Primary — Complete Voter Guide',
      sub:'June 2, 2026 · All Certified Statewide & Local Candidates',
      edu:'Education',career:'Career',issues:'Top Issues',
      inc:'Incumbent',leading:'Leading Candidates',all:'All Other Certified Candidates',
      fnote:'ⓘ All candidates from the official CA Secretary of State certified list (March 26, 2026). "Asian immigrant friendly" ratings reflect documented community ties and policy positions — not a personal endorsement. Leading candidates have detailed profiles; all other certified candidates are listed with their official ballot designation. Polling as of late May 2026. Top-two primary: top 2 advance to November. Primary: June 2, 2026. Sources: CA SoS · CalMatters · OC Vote · Ballotpedia · LAist · Voice of OC'},
  zh:{title:'橙县2026年初选 — 全体认证候选人完整指南',
      sub:'2026年6月2日 · 所有州级及地方认证候选人',
      edu:'教育背景',career:'职业经历',issues:'主要议题',
      inc:'现任',leading:'主要候选人',all:'其他所有认证候选人',
      fnote:'ⓘ 所有候选人均来自加州国务卿官方认证候选人名单（2026年3月26日）。"对亚裔移民友好"评级反映有记录的社区联系和政策立场，并非个人背书。主要候选人提供详细资料；其他认证候选人列出其官方选票头衔。民调截至2026年5月下旬。加州"前两名直接进入"初选制度：前两名进入11月大选。初选日期：2026年6月2日。资料来源：加州国务卿 · CalMatters · OC Vote · Ballotpedia · LAist · Voice of OC'}
};

// party class helper
function pc(p){return p==='D'?'D':p==='R'?'R':p==='G'?'G':p==='L'?'L':p==='P'?'P':p==='AI'?'AI':'N';}
function pLabel(p,l){
  const m={D:{en:'Democrat',zh:'民主党'},R:{en:'Republican',zh:'共和党'},G:{en:'Green',zh:'绿党'},
    L:{en:'Libertarian',zh:'自由意志党'},P:{en:'Peace & Freedom',zh:'和平与自由党'},
    AI:{en:'American Independent',zh:'美国独立党'},N:{en:'No Party Pref.',zh:'无党派'}};
  return (m[p]||m['N'])[l];
}

const races = [
// ── GOVERNOR ──────────────────────────────────────────────────────────────────
{id:'gov',
 en:{tab:'Governor',intro:'Governor Newsom is term-limited — 61 total candidates on the ballot. Top 2 advance to November regardless of party. A crowded Democratic field risks allowing two Republicans to advance. The governor commands a ~$300B budget.'},
 zh:{tab:'州长',intro:'纽森州长届满离职，共61名候选人参选。前2名不论党派进入11月大选。民主党候选人过多可能导致两名共和党人同时进入大选。州长掌管约3000亿美元预算。'},
 note:{en:'Polls (late May 2026): Becerra 23–25% · Hilton 20–21% · Steyer 15–19% · Bianco 13% · Porter 12%',
       zh:'民调（2026年5月下旬）：贝塞拉23–25% · 希尔顿20–21% · 斯泰尔15–19% · 比安科13% · 波特12%'},
 leading:[
  {init:'XB',p:'D',name:'Xavier Becerra',asian:'yes',inc:false,
   en:{edu:'Stanford University (B.A.); Stanford Law School (J.D.)',
       career:'U.S. Congressman (22 yrs); CA Attorney General (2017–2021); U.S. HHS Secretary under Biden; 100+ lawsuits vs. Trump administration',
       issues:['Defend state progressive policies vs. federal overreach','Healthcare access & Medi-Cal expansion','Housing affordability & homelessness','Immigrant due-process protections','Climate & clean energy'],
       asian:'Very friendly — Filipino-American; strong AAPI community ties; led major lawsuits defending immigrant rights'},
   zh:{edu:'斯坦福大学（文学士）；斯坦福法学院（法律博士）',
       career:'美国国会议员（22年）；加州检察长（2017–2021）；拜登政府卫生与公众服务部部长；领导逾100起针对特朗普政府的诉讼',
       issues:['捍卫州进步政策，对抗联邦干预','医疗保健获取与医疗补助扩展','住房负担能力与无家可归','移民正当程序保护','气候与清洁能源'],
       asian:'非常友好 — 菲裔美国人；与亚太裔社区关系密切；领导多项捍卫移民权利的重要诉讼'}},
  {init:'KP',p:'D',name:'Katie Porter',asian:'mod',inc:false,
   en:{edu:'Yale University (B.A.); Harvard Law School (J.D.)',
       career:'UC Irvine law professor; U.S. Representative for Orange County (2018–2024); known for whiteboard questioning of corporate executives',
       issues:['Eliminate income taxes for earners under $100K','Lower housing & drug costs','Corporate accountability','Environmental protection','Expanded healthcare access'],
       asian:'Friendly — represented large Korean/Vietnamese OC district; strong anti-price-gouging record'},
   zh:{edu:'耶鲁大学（文学士）；哈佛法学院（法律博士）',
       career:'加州大学尔湾分校法学教授；美国众议员（橙县，2018–2024）；以用白板质询企业高管著称',
       issues:['废除年收入10万美元以下人群的所得税','降低住房与药品成本','企业问责','环境保护','扩大医疗保健覆盖'],
       asian:'友好 — 曾代表橙县大量韩裔与越南裔社区；有强烈的反价格欺诈记录'}},
  {init:'TS',p:'D',name:'Tom Steyer',asian:'na',inc:false,
   en:{edu:'Yale University (B.A.); Yale School of Management (M.B.A.)',
       career:'Billionaire hedge fund founder; divested fossil fuel holdings; climate tech investor; 2020 presidential candidate',
       issues:['Build 1 million affordable homes','Challenge investor-owned utility monopolies','Climate action & clean energy','AI fee to support displaced workers','Raise property taxes on businesses'],
       asian:'Moderate — broad progressive coalition; no specific Asian-community program documented'},
   zh:{edu:'耶鲁大学（文学士）；耶鲁管理学院（工商管理硕士）',
       career:'亿万富翁对冲基金创始人（已出售化石燃料持股）；气候科技投资者；2020年总统候选人',
       issues:['建造100万套经济适用房','打破投资者所有公用事业公司的垄断','气候行动与清洁能源','对AI征费以支持被取代工人','提高企业财产税'],
       asian:'一般 — 广泛的进步主义联盟；无具体亚裔社区项目记录'}},
  {init:'SH',p:'R',name:'Steve Hilton',asian:'na',inc:false,
   en:{edu:'Oxford University (B.A., Philosophy Politics & Economics)',
       career:'Senior adviser to UK PM David Cameron (2010–2012); Fox News host (2017–2023); Silicon Valley crowdfunding platform co-founder',
       issues:['Suspend environmental regs to lower gas prices','Cut income taxes for middle class & wealthy','Open natural spaces for single-family housing','Fight "woke" school policies','Reduce government bureaucracy'],
       asian:'Neutral — supports legal immigration; no specific Asian-community outreach documented'},
   zh:{edu:'牛津大学（政治、哲学与经济学文学士）',
       career:'英国首相卡梅伦高级顾问（2010–2012）；福克斯新闻主持人（2017–2023）；在硅谷联合创办政治众筹平台',
       issues:['暂停环保法规以降低油价','为中产及富裕阶层减税','开放自然用地建设独栋住宅','反对学校中的"觉醒"政策','缩减政府官僚机构'],
       asian:'中立 — 支持合法移民；无具体亚裔社区外联记录'}},
  {init:'CB',p:'R',name:'Chad Bianco',asian:'na',inc:false,
   en:{edu:'California State University (B.S.)',
       career:'Riverside County Sheriff-Coroner (elected 2018, re-elected); endorsed by President Trump; former patrol deputy',
       issues:['Tough-on-crime & public safety','Oppose sanctuary immigration policies','Clear homeless encampments','Cut state spending & regulations','Second Amendment rights'],
       asian:'Neutral/negative — anti-sanctuary policies would affect undocumented Asian immigrants; strong enforcement stance'},
   zh:{edu:'加州州立大学（理学士）',
       career:'河滨县警长（2018年当选，已连任）；获特朗普总统背书；前巡逻警察',
       issues:['严厉打击犯罪与公共安全','反对"庇护"移民政策','清除无家可归者营地','削减州支出及法规','维护第二修正案权利'],
       asian:'中立/偏负面 — 反庙护市政策将影响无证件亚裔移民；强硬执法立场'}},
  {init:'MM',p:'D',name:'Matt Mahan',asian:'na',inc:false,
   en:{edu:'Stanford University (B.A.)',
       career:'Mayor of San Jose (2022–present); tech entrepreneur; nonprofit leader; touts reduced unsheltered homelessness in San Jose',
       issues:['Cut taxes on housing development & gas','Homelessness reduction','Fiscal pragmatism','Public safety reform'],
       asian:'Moderate — San Jose has one of the largest AAPI communities in CA; served diverse city'},
   zh:{edu:'斯坦福大学（文学士）',
       career:'圣何塞市长（2022至今）；科技创业者；非营利组织负责人；以减少圣何塞无家可归者著称',
       issues:['减少住房开发与汽油税','减少无家可归者','财政务实主义','公共安全改革'],
       asian:'一般 — 圣何塞是加州亚太裔人口最多的城市之一；服务多元城市'}},
  {init:'AV',p:'D',name:'Antonio Villaraigosa',asian:'na',inc:false,
   en:{edu:'UCLA (B.A.); UCLA School of Law (attended, no degree)',
       career:'Mayor of Los Angeles (2005–2013); CA Assembly Speaker; state assemblymember',
       issues:['Homebuyer assistance programs','Federal immigration agent task force','Housing affordability','Economic development'],
       asian:'Moderate — governed diverse LA with large Asian communities; mixed record on Chinatown displacement'},
   zh:{edu:'加州大学洛杉矶分校（文学士）；加州大学洛杉矶分校法学院（肄业）',
       career:'洛杉矶市长（2005–2013）；加州众议院议长；州众议员',
       issues:['购房援助项目','联邦移民执法工作组','住房负担能力','经济发展'],
       asian:'一般 — 治理拥有大量亚裔社区的多元洛杉矶；在唐人街搬迁问题上记录复杂'}},
 ],
 minor:[
  {p:'D',name:'Akinyemi Agbede',desig:'Mathematician'},{p:'D',name:'Mohammad Arif',desig:'Immigrants Organizer'},
  {p:'D',name:'Larry Azevedo',desig:'Businessman'},{p:'D',name:'Carolina Buhler',desig:'Civil Rights Advocate'},
  {p:'D',name:'Louis A. De Barraicua',desig:'Teacher/Business Owner'},{p:'D',name:'Sophia Edum-a-Sam',desig:'Project Manager'},
  {p:'D',name:'Derek Grasty',desig:'District Trustee/Educator'},{p:'D',name:'Joel E. Jacob',desig:'Business Owner/Entrepreneur'},
  {p:'D',name:'Gary Howard Kidgell',desig:'Building Consultant'},{p:'D',name:'Matthew Chase Levy',desig:'Entrepreneur/Physicist'},
  {p:'D',name:'Barack D. Obama Shaw',desig:'Business Owner'},{p:'D',name:'Thunder Parley',desig:'Market Analyst'},
  {p:'D',name:'Raji Rab',desig:'Aviator/Educator/Entrepreneur'},{p:'D',name:'Satish Rao',desig:'Professor'},
  {p:'D',name:'Scott P Shields',desig:'Chief Executive Officer'},{p:'D',name:'Eric Swalwell',desig:'U.S. Representative (suspended)'},
  {p:'D',name:'Tony K. Thurmond',desig:'CA Supt. of Public Instruction'},{p:'D',name:'Betty T. Yee',desig:'Family Care Navigator (suspended)'},
  {p:'D',name:'Erin "Zez" Zezulak',desig:'Consultant/Nurse/Businesswoman'},
  {p:'R',name:'James Athans Jr.',desig:'Real Estate Agent'},{p:'R',name:'Patricia De Luca Basualdo',desig:'Real Estate Broker'},
  {p:'R',name:'Randeep S. Dhillon',desig:'Economist/Farmer/Businessman'},{p:'R',name:'Rafael M. Hernandez',desig:'Businessman/Songwriter/Author'},
  {p:'R',name:'Alicia Olivia Lapp',desig:'(No Ballot Designation)'},{p:'R',name:'Leo Naranjo IV',desig:'Retired Military Sergeant'},
  {p:'R',name:'Tim Nelson',desig:'Diplomat/Rights Advocate'},{p:'R',name:'Gretha Solórzano',desig:'Retired Nuclear Engineer'},
  {p:'R',name:'Leo Samuel Zacky',desig:'Farmer/Businessman/Broadcaster'},{p:'R',name:'David Zickefoose',desig:'Real Estate Investor'},
  {p:'L',name:'Tom Woodard',desig:'Retired CEO'},{p:'P',name:'Ramsey Robinson',desig:'School Social Worker'},
  {p:'N',name:'Naomi Bar-Lev',desig:'Musician/Proprietor/Writer'},{p:'N',name:'Joseph Cabrera',desig:'Business Administrator'},
  {p:'N',name:'Elaine Culotti',desig:'Entrepreneur/Farmer/Developer'},{p:'N',name:'LivingForGod AndCountry DeMott',desig:'Logistical Professional/Chaplain'},
  {p:'N',name:'Serge Fiankan',desig:'Real Estate Broker'},{p:'N',name:'Lukasz Adam Filinski',desig:'Father'},
  {p:'N',name:'Max Fomin',desig:'Business Owner/Father'},{p:'N',name:'Don J. Grundmann',desig:'Doctor of Chiropractic'},
  {p:'N',name:'Jon Henderson',desig:'Business Owner'},{p:'N',name:'Lewis Herms',desig:'(No Ballot Designation)'},
  {p:'N',name:'Dawit Kellel',desig:'Father'},{p:'N',name:'Anne Komarovsk',desig:'Communications Executive'},
  {p:'N',name:'Duane Terrence Loynes Jr.',desig:'(No Ballot Designation)'},{p:'N',name:'Amanda Martin',desig:'Mother/Builder/Entrepreneur'},
  {p:'N',name:'Brent Maupin',desig:'Civil Engineer'},{p:'N',name:'Daniel Mercuri',desig:'Father/Author/Businessman'},
  {p:'N',name:'Mauro Alberto Orozco',desig:'Small Business Owner'},{p:'N',name:'Reza Safarnejad',desig:'Small Business Owner'},
  {p:'N',name:'Sam Sandak',desig:'Filmmaker'},{p:'N',name:'Christine R. Sarmiento',desig:'Public Health Nurse'},
  {p:'N',name:'Frederic C. Schultz',desig:'Human Rights Attorney'},{p:'N',name:'Margaret Trowe',desig:'Hotel Worker'},
  {p:'N',name:'Nancy D. Young',desig:'CEO/Businesswoman/Pastor'},
 ]},

// ── LT. GOVERNOR ─────────────────────────────────────────────────────────────
{id:'ltgov',
 en:{tab:'Lt. Governor',intro:'The Lt. Governor acts when the governor leaves California, can break State Senate ties, and sits on UC, CSU, and community college boards. Budget ~$3M. 16 certified candidates.'},
 zh:{tab:'副州长',intro:'副州长在州长离州期间代行职权，可打破州参议院平局，并担任加大、加州州立大学及社区学院委员会成员。年度预算约300万美元。共16名认证候选人。'},
 leading:[
  {init:'FM',p:'D',name:'Fiona Ma',asian:'yes',inc:false,
   en:{edu:'SF State University (B.S.); Golden Gate University (M.B.A.); CSU Sacramento (M.P.A.)',
       career:'CA State Treasurer (2019–2027); Board of Equalization (2014–2018); CA Assemblymember (4 terms); San Francisco Supervisor',
       issues:['State financing for affordable housing','Clean energy investment','Small business support','Higher education funding'],
       asian:'Very friendly — Chinese-American; first Asian American woman CA Treasurer; deep AAPI community ties statewide'},
   zh:{edu:'旧金山州立大学（理学士）；金门大学（工商管理硕士）；加州州立大学萨克拉门托分校（公共行政硕士）',
       career:'加州财务长（2019–2027）；税收均等委员会委员（2014–2018）；加州众议员（4届）；旧金山市监察官',
       issues:['利用州融资推动经济适用房建设','清洁能源投资','小企业支持','高等教育经费'],
       asian:'非常友好 — 华裔美国人；加州首位亚裔女性财务长；与全州亚太裔社区关系深厚'}},
  {init:'OM',p:'D',name:'Oliver Ma',asian:'yes',inc:false,
   en:{edu:'UC Berkeley (B.A., 2019); Harvard Law School (J.D.)',
       career:'Civil rights attorney (Bakersfield & Central Valley); won injunction protecting Central Valley from immigration raids; defended immigrant families against ICE; AAPI youth leadership developer; tenant rights advocate',
       issues:['Protect immigrant families from ICE raids; shut down for-profit detention centers','Tuition-free UC, CSU & community college','Ban corporate landlords from buying single-family homes','Divest university funds from conflicts abroad','Tenant protections & rent stabilization'],
       asian:'Very friendly — son of immigrants; Southern CA AAPI background; career built on defending Asian & immigrant communities from deportation and housing discrimination; endorsed by CA Democratic Socialists'},
   zh:{edu:'加州大学伯克利分校（文学士，2019年）；哈佛法学院（法律博士）',
       career:'公民权利律师（贝克斯菲尔德及中央谷地）；赢得保护中央谷地免受移民搜查的禁令；为移民家庭抗击ICE；亚太裔青少年领导力培养者；租户权益倡导者',
       issues:['保护移民家庭免受ICE搜查；关闭营利性拘留中心','加大、加州州立大学及社区学院免学费','禁止企业房东购买独栋住宅','将大学资金从海外冲突中撤资','租户保护与租金稳定'],
       asian:'非常友好 — 移民家庭之子；南加州亚太裔背景；以保护亚裔和移民社区免受驱逐和住房歧视为职业；获加州民主社会主义者背书'}},
  {init:'JF',p:'D',name:'Josh Fryday',asian:'na',inc:false,
   en:{edu:'Stanford University (B.A.); Stanford Law School (J.D.)',
       career:'Head of Gov. Newsom\'s volunteer office (2019–present); Mayor of Novato; COO of NextGen America; former Naval officer',
       issues:['Civic volunteerism & engagement','Clean energy transition','Public education funding','Housing affordability'],
       asian:'Moderate — broad democratic coalition; endorsed by CA Teachers Association'},
   zh:{edu:'斯坦福大学（文学士）；斯坦福法学院（法律博士）',
       career:'纽森州长志愿者办公室主任（2019至今）；诺瓦托市市长；NextGen America首席运营官；前海军军官',
       issues:['志愿服务与公民参与','清洁能源转型','公共教育经费','住房负担能力'],
       asian:'一般 — 民主党广泛联盟；获加州教师协会支持'}},
  {init:'MT',p:'D',name:'Michael Tubbs',asian:'na',inc:false,
   en:{edu:'Stanford University (B.A., B.S.)',
       career:'Youngest/first Black mayor of Stockton (age 26, 2016–2020); pioneered universal basic income program; leads nonprofit End Poverty CA',
       issues:['Universal basic income expansion','End child poverty','Criminal justice reform','Affordable housing'],
       asian:'Moderate — racial equity focus includes AAPI communities; UBI benefits low-income Asian families'},
   zh:{edu:'斯坦福大学（文学士/理学士）',
       career:'26岁当选斯托克顿市长，成为最年轻、首位黑人市长（2016–2020）；主导全民基本收入试点；领导非营利组织"终结加州贫困"',
       issues:['扩大全民基本收入试点','消除儿童贫困','刑事司法改革','经济适用房'],
       asian:'一般 — 种族平等议题涵盖亚太裔社区；全民基本收入惠及低收入亚裔家庭'}},
  {init:'GR',p:'R',name:'Gloria Romero',asian:'na',inc:false,
   en:{edu:'CSU (B.A., M.A., Ph.D.)',
       career:'CA State Senator (12 years); first woman CA Senate Majority Leader (2005–2008); switched to Republican 2024; ally of Steve Hilton',
       issues:['School choice & charter schools','Parental rights in education','Oppose COVID mandates','Border security'],
       asian:'Neutral — school choice positions could benefit some Asian families'},
   zh:{edu:'加州州立大学（文学士、文学硕士、博士）',
       career:'加州州参议员（12年）；2005–2008年首位女性参议院多数党领袖；2024年转籍共和党；希尔顿的政治盟友',
       issues:['学校选择权与特许学校','教育中的家长权利','反对新冠强制措施','边境安全'],
       asian:'中立 — 学校选择权立场或惠及部分亚裔家庭'}},
 ],
 minor:[
  {p:'D',name:'Janelle Kellman',desig:'Climate Risk Executive / Env. Attorney'},{p:'D',name:'Jeyson Lopez',desig:'Customer Experience Consultant'},
  {p:'D',name:'Tim Myers',desig:'Businessman/Musician/Producer'},{p:'D',name:'Abdur Rahman Sikder',desig:'Professor'},
  {p:'R',name:'Ebie Lynch',desig:'Business Owner/Nurse'},{p:'R',name:'David Collenberg',desig:'Farmer/Business Owner'},
  {p:'R',name:'David Fennell',desig:'Businessman'},{p:'R',name:'Skip Shelton',desig:'Defense Technology Executive'},
  {p:'P',name:'Alice Stek',desig:'Physician/OBGYN'},{p:'N',name:'Rakesh Christian',desig:'Business Owner'},
  {p:'N',name:'Sean Collinson',desig:'Mediator'},
 ]},

// ── SECRETARY OF STATE ────────────────────────────────────────────────────────
{id:'sos',
 en:{tab:'Sec. of State',intro:'Oversees all CA elections, certifies candidates & ballot initiatives, manages business filings, and maintains state archives. 4 certified candidates.'},
 zh:{tab:'国务卿',intro:'监督加州所有选举，认证候选人及提案，管理商业备案，维护州档案。共4名认证候选人。'},
 leading:[
  {init:'SW',p:'D',name:'Shirley Weber',asian:'mod',inc:true,
   en:{edu:'UCLA (B.A., M.A., Ph.D. in Communication)',
       career:'First Black CA Secretary of State (appointed 2021, elected 2022); CA Assemblymember (8 years); implemented permanent universal mail-in voting',
       issues:['Election accuracy over speed','Universal vote-by-mail protection','Voter access & anti-suppression','Business filing modernization'],
       asian:'Friendly — strong civil rights record; protective of immigrant voter registration; broad community access focus'},
   zh:{edu:'加州大学洛杉矶分校（传播学文学士、文学硕士、博士）',
       career:'加州首位黑人国务卿（2021年获任命，2022年当选）；加州众议员（8年）；实施永久性全民邮寄投票',
       issues:['选举准确性优先于速度','保护全民邮寄投票制度','选民参与与反压制','商业备案现代化'],
       asian:'友好 — 广泛的公民权利记录；对移民选民登记保护有力'}},
  {init:'DW',p:'R',name:'Don Wagner',asian:'na',inc:false,
   en:{edu:'UCLA (B.A.); University of Michigan Law School (J.D.)',
       career:'OC Supervisor District 3 (2019–present); Mayor of Irvine; CA Assemblymember 68th District (2010–2016)',
       issues:['Election integrity & voter ID requirements','Faster ballot counting & certification','Restrict mail-in voting expansion','Voter roll accuracy'],
       asian:'Neutral — voter ID push could burden some naturalized citizen voters; anti-sanctuary stances'},
   zh:{edu:'加州大学洛杉矶分校（文学士）；密歇根大学法学院（法律博士）',
       career:'橙县第3选区督察（2019至今）；欧文市市长；加州第68选区众议员（2010–2016）',
       issues:['选举诚信与投票身份证要求','加快计票与认证速度','限制邮寄投票扩展','选民名册准确性'],
       asian:'中立 — 投票身份证推动可能加重部分已归化公民的负担；持反庙护市立场'}},
 ],
 minor:[
  {p:'G',name:'Gary N. Blenner',desig:'Teacher'},{p:'G',name:'Michael Feinstein',desig:'Electoral Reform Consultant'},
 ]},

// ── ATTORNEY GENERAL ──────────────────────────────────────────────────────────
{id:'ag',
 en:{tab:'Atty. General',intro:'California\'s top law enforcement officer — consumer protection, environmental enforcement, civil rights, and directing state lawsuits vs. federal policy. 3 certified candidates.'},
 zh:{tab:'总检察长',intro:'加州最高执法官员，负责消费者保护、环境执法、公民权利，并主导加州对联邦政策的诉讼。共3名认证候选人。'},
 leading:[
  {init:'RB',p:'D',name:'Rob Bonta',asian:'yes',inc:true,
   en:{edu:'Yale University (B.A.); Yale Law School (J.D.)',
       career:'CA Attorney General (appointed 2021, elected 2022); CA Assemblymember (2012–2021, East Bay); 50+ lawsuits vs. Trump administration',
       issues:['Defend abortion & reproductive rights','Environmental law enforcement','Consumer protection & housing law','Immigrant rights vs. ICE overreach','Criminal justice reform'],
       asian:'Very friendly — Filipino-American; strong AAPI advocate; aggressively defended immigrant rights against Trump enforcement'},
   zh:{edu:'耶鲁大学（文学士）；耶鲁法学院（法律博士）',
       career:'加州总检察长（2021年获任命，2022年当选）；加州众议员（2012–2021，东湾）；已提起逾50起针对特朗普政府的诉讼',
       issues:['捍卫堕胎与生育权利','环境法律执法','消费者保护与住房法律','移民权利对抗ICE越权','刑事司法改革'],
       asian:'非常友好 — 菲裔美国人；亚太裔社区的有力倡导者；积极捍卫移民权利对抗特朗普执法'}},
  {init:'MG',p:'R',name:'Michael E. Gates',asian:'na',inc:false,
   en:{edu:'UC Davis (B.A.); Loyola Law School (J.D.)',
       career:'Huntington Beach City Attorney (10 years); Deputy Asst. AG U.S. DOJ Civil Rights Division (2025); trial attorney',
       issues:['Tougher criminal enforcement','Challenge state housing mandates overriding cities','Second Amendment rights','Fight lenient criminal justice policies','Parental rights'],
       asian:'Neutral — fought affordable housing mandates; HB has OC\'s largest SE Asian community'},
   zh:{edu:'加州大学戴维斯分校（文学士）；洛约拉法学院（法律博士）',
       career:'亨廷顿海滩市检察官（10年）；美国司法部公民权利部门助理检察长（2025）；庭审律师',
       issues:['强化刑事执法','挑战凌驾于城市之上的州住房强制要求','维护第二修正案权利','反对"宽松"刑事司法政策','家长权利'],
       asian:'中立 — 曾反对住房强制令；亨廷顿海滩是橙县东南亚裔最大社区'}},
 ],
 minor:[{p:'G',name:'Marjorie Mikels',desig:'Attorney/Justice Advocate'}]},

// ── CONTROLLER ────────────────────────────────────────────────────────────────
{id:'ctrl',
 en:{tab:'Controller',intro:'Chief fiscal officer — manages payroll for 240,000+ state employees, audits government spending, tracks state finances. 3 certified candidates.'},
 zh:{tab:'审计长',intro:'首席财务官，管理超过24万名州政府雇员的薪资，审计政府支出，追踪州财政状况。共3名认证候选人。'},
 leading:[
  {init:'MC',p:'D',name:'Malia Cohen',asian:'na',inc:true,
   en:{edu:'Spelman College (B.A.); Middlebury Institute of International Studies (M.A.)',
       career:'CA Controller (2023–present); CA Board of Equalization member (2018–2023); San Francisco Board of Supervisors (2010–2018)',
       issues:['Fiscal transparency & accountability','Cautious budget spending','Audit state programs for efficiency','Pay equity & workplace fairness'],
       asian:'Moderate — broad democratic coalition; no specific documented Asian-community stance'},
   zh:{edu:'斯佩尔曼学院（文学士）；明德大学蒙特雷国际研究学院（文学硕士）',
       career:'加州审计长（2023至今）；税收均等委员会委员（2018–2023）；旧金山市监察官（2010–2018）',
       issues:['财政透明与政府问责','审慎预算支出','审计州政府项目以提高效率','薪酬公平与职场公正'],
       asian:'一般 — 广泛的民主党联盟；无具体亚裔社区立场记录'}},
  {init:'HM',p:'R',name:'Herb Morgan',asian:'na',inc:false,
   en:{edu:'UCLA (B.A.); UC Berkeley Haas (M.B.A.)',career:'Chief Investment Officer (private sector financial industry)',
       issues:['Investigate state spending fraud','Cut wasteful government programs','Return tax surplus to taxpayers','Financial deregulation'],
       asian:'Neutral — no specific record on Asian community issues'},
   zh:{edu:'加州大学洛杉矶分校（文学士）；加州大学伯克利分校哈斯商学院（工商管理硕士）',career:'首席投资官（私营金融行业）',
       issues:['调查州政府支出欺诈','削减浪费性政府项目','将税收盈余返还纳税人','金融放松监管'],
       asian:'中立 — 无关于亚裔社区的具体记录'}},
 ],
 minor:[{p:'P',name:'Meghann Adams',desig:'School Bus Driver / Union President'}]},

// ── TREASURER ─────────────────────────────────────────────────────────────────
{id:'treas',
 en:{tab:'Treasurer',intro:'Manages California\'s $100B+ investment portfolio, oversees bond sales, finances affordable housing & infrastructure. Fiona Ma (incumbent) is running for Lt. Governor. 6 certified candidates.'},
 zh:{tab:'财务长',intro:'管理加州逾1000亿美元的投资组合，监督债券发行，为经济适用房和基础设施提供资金。现任财务长马凤美竞选副州长。共6名认证候选人。'},
 leading:[
  {init:'EK',p:'D',name:'Eleni Kounalakis',asian:'na',inc:false,
   en:{edu:'Brown University (B.A.); UC Berkeley Haas (M.B.A.)',
       career:'CA Lt. Governor (2019–2027); U.S. Ambassador to Hungary under Obama (2010–2013); real estate developer',
       issues:['Direct state funds to affordable housing','Green infrastructure bonds','Small business capital access','Workforce apprenticeship expansion'],
       asian:'Moderate — broad democratic coalition; ambassador background brings international perspective'},
   zh:{edu:'布朗大学（文学士）；加州大学伯克利分校哈斯商学院（工商管理硕士）',
       career:'加州副州长（2019–2027）；奥巴马政府驻匈牙利大使（2010–2013）；房地产开发商',
       issues:['将州资金导向经济适用房','绿色基础设施债券','中小企业融资','扩展学徒计划'],
       asian:'一般 — 广泛的民主党联盟；大使经历体现国际视野'}},
  {init:'AC',p:'D',name:'Anna Caballero',asian:'na',inc:false,
   en:{edu:'UC Santa Cruz (B.A.); UC Davis School of Law (J.D.)',
       career:'CA State Senator (12th District); CA Assemblymember; Mayor of Salinas; agricultural policy specialist',
       issues:['Rural & agricultural community investment','Water infrastructure','Affordable housing bonds','Workforce development'],
       asian:'Moderate — Central Valley focus; some AAPI farmworker community overlap'},
   zh:{edu:'加州大学圣克鲁斯分校（文学士）；加州大学戴维斯分校法学院（法律博士）',
       career:'加州第12选区州参议员；加州众议员；萨利纳斯市长；农业政策专家',
       issues:['农村与农业社区投资','水利基础设施','经济适用房债券','劳动力发展'],
       asian:'一般 — 专注中央谷地；与部分亚太裔农场工人社区有交集'}},
  {init:'TV',p:'D',name:'Tony Vazquez',asian:'na',inc:false,
   en:{career:'Member, State Board of Equalization; former Santa Monica Mayor',
       issues:['State investment in infrastructure','Housing finance reform','Small business support'],
       asian:'Neutral — local government background; no documented Asian-community focus'},
   zh:{career:'税收均等委员会委员；前圣塔莫尼卡市市长',
       issues:['州政府基础设施投资','住房金融改革','小企业支持'],
       asian:'中立 — 地方政府背景；无记录的亚裔社区关注点'}},
 ],
 minor:[
  {p:'R',name:'Jennifer Hawks',desig:'Retired Businesswoman'},{p:'R',name:'David Serpa',desig:'Businessman/Author/Father'},
  {p:'G',name:'Glenn Turner',desig:'(No Ballot Designation)'},
 ]},

// ── INSURANCE COMMISSIONER ────────────────────────────────────────────────────
{id:'ins',
 en:{tab:'Ins. Commissioner',intro:'Regulates California\'s trillion-dollar insurance industry. Incumbent Ricardo Lara is term-limited. Wildfires are the defining issue — millions of Californians have lost home coverage. 13 certified candidates.'},
 zh:{tab:'保险专员',intro:'监管加州万亿美元级别的保险行业。现任专员拉拉届满离职。山火是核心议题——数百万加州居民已失去住房保险覆盖。共13名认证候选人。'},
 leading:[
  {init:'JK',p:'D',name:'Jane Kim',asian:'yes',inc:false,
   en:{edu:'Stanford University (B.A. Political Science & Asian American Studies); UC College of the Law SF (J.D.)',
       career:'Civil rights attorney; community organizer; San Francisco Board of Supervisors (2011–2018); worked with immigrant communities',
       issues:['State-run insurance plan for wildfire areas','Address climate disaster proactively','Consumer affordability & rate controls','Renter & homeowner protections'],
       asian:'Very friendly — Korean-American; B.A. in Asian American Studies; deep SF AAPI community roots; civil rights work for immigrant communities'},
   zh:{edu:'斯坦福大学（政治学及亚裔美国人研究文学士）；旧金山大学法学院（法律博士）',
       career:'公民权利律师；社区组织者；旧金山市监察官（2011–2018）；曾为移民社区提供法律服务',
       issues:['为山火高危地区建立州立保险计划','主动应对气候灾害','消费者负担能力与费率管控','房客与房主保护'],
       asian:'非常友好 — 韩裔美国人；主修亚裔美国人研究；旧金山亚太裔社区深厚根基；为移民社区从事公民权利法律工作'}},
  {init:'BA',p:'D',name:'Ben Allen',asian:'na',inc:false,
   en:{edu:'Harvard University (B.A.); Yale Law School (J.D.)',
       career:'CA State Senator (26th/24th District, 2014–2026); Santa Monica Community College Board',
       issues:['Force insurers to stay in wildfire zones','Create public insurance option','Climate resilience investment','Consumer protection'],
       asian:'Moderate — served diverse coastal district including Korean communities'},
   zh:{edu:'哈佛大学（文学士）；耶鲁法学院（法律博士）',
       career:'加州第26/24选区州参议员（2014–2026）；圣塔莫尼卡社区学院委员会成员',
       issues:['强制保险公司留在山火高危区','创建公共保险选项','气候韧性投资','消费者保护'],
       asian:'一般 — 服务包含韩裔社区的多元海岸选区'}},
  {init:'SB',p:'D',name:'Steven Bradford',asian:'na',inc:false,
   en:{edu:'CSU Dominguez Hills (B.A.)',
       career:'CA State Senator (35th District, 2016–2024); CA Assemblymember (2009–2016); Gardena City Councilmember; CA Treasurer Board member',
       issues:['Strengthen state insurance regulations','Wildfire risk & insurance availability','Consumer price controls','Climate adaptation'],
       asian:'Moderate — long legislative career serving diverse CA; no specific AAPI focus documented'},
   zh:{edu:'加州州立大学多明戈斯山分校（文学士）',
       career:'加州第35选区州参议员（2016–2024）；加州众议员（2009–2016）；加迪纳市议员；加州财务局委员会成员',
       issues:['强化州保险监管','野火风险与保险可用性','消费者价格管控','气候适应'],
       asian:'一般 — 长期立法生涯服务多元加州；无具体亚太裔关注记录'}},
  {init:'SK',p:'R',name:'Stacy Korsgaden',asian:'na',inc:false,
   en:{edu:'CSU Fresno (B.S. Business)',career:'Insurance industry veteran (35+ years); licensed insurance trainer & educator',
       issues:['Private market solutions — less regulation','Streamline insurer approvals','Oppose government-run insurance','Wildfire mitigation via property hardening'],
       asian:'Neutral — private market focus; no documented Asian-community outreach'},
   zh:{edu:'加州州立大学弗雷斯诺分校（商学理学士）',career:'保险行业从业35年以上；持牌保险培训师与教育者',
       issues:['私人市场解决方案——减少监管','简化保险公司审批流程','反对政府主导的保险项目','通过房产加固降低山火风险'],
       asian:'中立 — 私人市场导向；无记录的亚裔社区外联活动'}},
 ],
 minor:[
  {p:'D',name:'Patrick Wolff',desig:'Financial Analyst'},{p:'R',name:'Eric Thor Aarnio',desig:'Contractor'},
  {p:'R',name:'Merritt Farren',desig:'Consumer Advocate/Attorney'},{p:'R',name:'Robert P Howell',desig:'Cybersecurity Company CEO'},
  {p:'R',name:'Sean Lee',desig:'Financial Services Executive'},{p:'AI',name:'Keith W. Davis',desig:'Insurance Agent'},
  {p:'P',name:'Eduardo "Lalo" Vargas',desig:'Science Teacher'},
 ]},

// ── SUPT. OF PUBLIC INSTRUCTION ───────────────────────────────────────────────
{id:'supt',
 en:{tab:'Schools Supt.',intro:'Oversees CA K–12 system: ~6M students, ~$115B budget. Nonpartisan race — majority winner takes office outright; otherwise top 2 advance to November. 10 certified candidates.'},
 zh:{tab:'公共教育总监',intro:'监管加州幼至12年级教育体系：约600万学生，年度预算约1150亿美元。无党派选举——获多数票者直接当选；否则前两名进入11月大选。共10名认证候选人。'},
 leading:[
  {init:'TH',p:'N',name:'Tony Thurmond',asian:'na',inc:true,
   en:{edu:'Occidental College (B.A.); University of Pittsburgh (M.S.W.)',
       career:'CA Supt. of Public Instruction (2019–present); CA Assemblymember; former social worker',
       issues:['Dyslexia screening & tutoring investment','Billionaire wealth tax to fund schools','Universal preschool expansion','Mental health resources in schools','Immigrant student protections'],
       asian:'Moderate — advocates immigrant student protections; supports multilingual education; broad public education champion'},
   zh:{edu:'西方学院（文学士）；匹兹堡大学（社会工作硕士）',
       career:'加州公共教育总监（2019至今）；加州众议员；前社会工作者',
       issues:['阅读障碍筛查与辅导投入','对亿万富翁征收财富税以资助学校','扩展全民学前教育','在校心理健康资源','移民学生保护'],
       asian:'一般 — 倡导移民学生保护；支持多语言教育；广泛的公共教育倡导者'}},
  {init:'NH',p:'N',name:'Nichelle Henderson',asian:'na',inc:false,
   en:{edu:'USC (B.A.); USC Rossier School of Education (Ed.D.)',career:'LAUSD Deputy Superintendent; curriculum & instruction leader',
       issues:['Classroom reading reform (phonics-based)','Teacher recruitment & retention','School safety','Career & technical education'],
       asian:'Moderate — LAUSD experience covers large AAPI student population; strong equity focus'},
   zh:{edu:'南加州大学（文学士）；南加州大学罗西尔教育学院（教育学博士）',career:'洛杉矶联合学区副督学；课程与教学负责人',
       issues:['课堂阅读改革（基于自然拼读法）','教师招募与留任','改善校园安全','职业与技术教育'],
       asian:'一般 — 洛杉矶联合学区经验涵盖大量亚太裔学生群体；注重教育公平'}},
 ],
 minor:[
  {p:'N',name:'Richard Barrera',desig:'State Superintendent Advisor'},{p:'N',name:'Wendy Castaneda Leal',desig:'School District Superintendent'},
  {p:'N',name:'Frank Lara',desig:'Teacher/Union VP'},{p:'N',name:'Ainye Long',desig:'Public School Teacher'},
  {p:'N',name:'Gus Mattammal',desig:'Educator/Executive/Author'},{p:'N',name:'Al Muratsuchi',desig:'Assemblymember/Classroom Educator'},
  {p:'N',name:'Josh Newman',desig:'Educator/Strategic Advisor'},{p:'N',name:'Anthony Rendon',desig:'Democracy Advocate/Educator'},
  {p:'N',name:'Sonja Shaw',desig:'School District President'},
 ]},

// ── OC SUPERVISOR DISTRICT 2 ──────────────────────────────────────────────────
{id:'d2',
 en:{tab:'OC Sup. D2',intro:'District 2: Santa Ana plus parts of Anaheim, Garden Grove, Orange & Tustin. ~62% Latino, strong Democratic lean. Incumbent Vicente Sarmiento running for re-election.'},
 zh:{tab:'橙县第2督察区',intro:'第2选区：圣安娜市及阿纳海姆、花园园、奥兰治、塔斯廷的部分地区。约62%为拉丁裔，民主党优势明显。现任督察萨缅托寻求连任。'},
 leading:[
  {init:'VS',p:'D',name:'Vicente Sarmiento',asian:'mod',inc:true,
   en:{edu:'UC Berkeley (B.S. Economics); UCLA School of Law (J.D.); Harvard Kennedy School',
       career:'OC Supervisor Dist. 2 (2023–present); Mayor of Santa Ana (2020–2022); Santa Ana City Councilmember (2007–2020); OC Water District Board (2013–2020); private attorney',
       issues:['Homelessness reduction & public healthcare','Community public safety','Government transparency & accountability','Immigration-friendly community policies','Affordable housing & workers\' rights'],
       asian:'Moderate — champions immigrant communities broadly; Santa Ana has Vietnamese & Korean communities; supported cultural events'},
   zh:{edu:'加州大学伯克利分校（经济学理学士）；加州大学洛杉矶分校法学院（法律博士）；哈佛肯尼迪学院',
       career:'橙县第2选区督察（2023至今）；圣安娜市长（2020–2022）；圣安娜市议员（2007–2020）；橙县水务局董事会成员（2013–2020）；私人律师',
       issues:['减少无家可归者及改善公共医疗','社区公共安全','政府透明度与问责制','对移民友好的社区政策','经济适用房与工人权益'],
       asian:'较为友好 — 广泛倡导移民社区权益；圣安娜有越南裔与韩裔社区；曾支持文化活动'}},
 ],minor:[]},

// ── OC SUPERVISOR DISTRICT 4 ──────────────────────────────────────────────────
{id:'d4',
 en:{tab:'OC Sup. D4',intro:'District 4: Brea, Buena Park, Fullerton, La Habra, Placentia, Stanton & parts of Anaheim. Incumbent Doug Chaffee is termed out. Voter registration: 40% D, 31% R, 23% NPP.'},
 zh:{tab:'橙县第4督察区',intro:'第4选区：布雷亚、博纳公园、富勒顿、拉哈布拉、普拉森蒂亚、斯坦顿及阿纳海姆部分地区。现任督察查菲届满离职。选民注册：民主党40%、共和党31%、无党派23%。'},
 leading:[
  {init:'CT',p:'D',name:'Connor Traut',asian:'mod',inc:false,
   en:{edu:'Chapman University (B.A. Economics & Poli Sci; J.D.)',
       career:'Personal injury attorney at family law firm; Buena Park City Councilmember (2018–present); Mayor of Buena Park (2025–present); Centralia School District Board (2014–2018)',
       issues:['Climate action & 100% renewable energy','Homelessness & affordable housing','Public safety & parks investment','Senior services & affordability','Road infrastructure'],
       asian:'Moderate — Buena Park has significant Vietnamese & Korean communities he has served as council member & mayor'},
   zh:{edu:'查普曼大学（经济学及政治学文学士；法律博士）',
       career:'家族个人伤害律师事务所律师；博纳公园市议员（2018至今）；博纳公园市长（2025至今）；中央联合学区教育委员会成员（2014–2018）',
       issues:['气候行动与100%可再生能源','解决无家可归问题与经济适用房','公共安全与公园投资','老年人服务与生活负担能力','道路基础设施'],
       asian:'较为友好 — 博纳公园有大量越南裔和韩裔社区，他以议员和市长身份一直为其服务'}},
  {init:'FJ',p:'N',name:'Fred Jung',asian:'yes',inc:false,
   en:{edu:'Sunny Hills High School (Fullerton); University of Southern California',
       career:'Korean-born immigrant; Fullerton Mayor (2021–2023, 2025–present); first Korean American Fullerton council member (2021); OCTA & Metropolitan Water District board; nonprofit youth sports founder; jazz magazine publisher',
       issues:['Fiscal accountability & anti-corruption','Economic growth & small business','Homelessness & housing affordability','Public safety & infrastructure','Water policy & regional governance'],
       asian:'Very friendly — Korean-born immigrant himself; first Korean American Fullerton council member; deeply embedded in OC Korean and broader Asian immigrant community'},
   zh:{edu:'富勒顿阳光山高中；南加州大学',
       career:'韩国出生移民；富勒顿市长（2021–2023，2025至今）；富勒顿市首位韩裔议员（2021年）；橙县交通局及大都会水务局董事会成员；非营利青少年体育组织创始人；爵士乐杂志出版人',
       issues:['财政问责与反腐败','经济增长与小企业支持','解决无家可归问题与住房负担能力','公共安全与基础设施','水务政策与区域治理'],
       asian:'非常友好 — 本人即为韩国出生的移民；富勒顿市首位韩裔议员；深度融入橙县韩裔及广大亚裔移民社区'}},
  {init:'RE',p:'D',name:'Rose Espinoza',asian:'na',inc:false,
   en:{career:'La Habra City Councilmember (25+ years); Mayor of La Habra; community nonprofit leader ("Rosie\'s Garage")',
       issues:['Social safety net & senior services','Affordable housing & renters\' rights','Working-class family support','Community nonprofits & youth services'],
       asian:'Moderate — has worked with diverse communities; primary focus is on Latino working families'},
   zh:{career:'拉哈布拉市议员（25年以上）；拉哈布拉市长；社区非营利组织负责人（"罗西的车库"）',
       issues:['社会安全网与老年人福利','经济适用房与租户权益','工薪家庭支持','社区非营利组织与青少年服务'],
       asian:'一般 — 曾与多元社区合作；主要关注拉丁裔工薪家庭'}},
  {init:'TS2',p:'R',name:'Tim Shaw',asian:'na',inc:false,
   en:{career:'La Habra City Councilmember (long-term); OC Board of Education Trustee; real estate professional; sole Republican in the race',
       issues:['Fiscal conservatism & lower taxes','Public safety & law enforcement support','Parental rights in education','Government efficiency & accountability'],
       asian:'Neutral — no documented Asian-community outreach or specific positions'},
   zh:{career:'拉哈布拉市长期市议员；橙县教育局委员；房地产专业人士；该选区唯一共和党候选人',
       issues:['财政保守主义与降低税收','公共安全与支持执法','教育中的家长权利','提升政府效率与问责'],
       asian:'中立 — 无记录的亚裔社区外联活动或具体立场'}},
 ],minor:[]},

// ── OC SUPERVISOR DISTRICT 5 ──────────────────────────────────────────────────
{id:'d5',
 en:{tab:'OC Sup. D5',intro:'District 5: South OC — Costa Mesa, Irvine (part), Laguna Beach, Laguna Niguel, Laguna Hills, Laguna Woods, Aliso Viejo, San Juan Capistrano, San Clemente, Coto de Caza, Ladera Ranch. OC\'s largest (436K+ voters), most Republican (38% R, 33% D).'},
 zh:{tab:'橙县第5督察区',intro:'第5选区：橙县南部——科斯塔梅萨、尔湾（部分）、拉古纳海滩、拉古纳尼格尔、拉古纳山、拉古纳森林、阿利索维耶霍、圣胡安卡皮斯特拉诺、圣克莱门特、科托德卡扎、拉德拉牧场等。橙县选民最多（逾43.6万），共和党基础最强（共和党38%、民主党33%）。'},
 leading:[
  {init:'KF',p:'D',name:'Katrina Foley',asian:'mod',inc:true,
   en:{edu:'UCLA (B.A. English & Women\'s Studies); Seattle University School of Law (J.D.)',
       career:'OC Vice Chair & Dist. 5 Supervisor (2023–present); OC Dist. 2 Supervisor (2021–2023); Mayor of Costa Mesa (2016–17, 2018–21); Costa Mesa City Councilmember (2004–10, 2014–18); attorney',
       issues:['Homelessness reduction (announced 32% decrease in District 5)','Wildfire preparedness & fire safety','Senior services & mental health funding','Environmental protection & clean beaches','Government accountability & fiscal oversight'],
       asian:'Moderate — supports immigrant-inclusive community services; south OC has growing Korean/Chinese/Vietnamese communities; no anti-immigrant record'},
   zh:{edu:'加州大学洛杉矶分校（英语与女性研究文学士）；西雅图大学法学院（法律博士）',
       career:'橙县副主席兼第5选区督察（2023至今）；橙县第2选区督察（2021–2023）；科斯塔梅萨市长（2016–17，2018–21）；科斯塔梅萨市议员（2004–10，2014–18）；律师',
       issues:['减少无家可归者（已宣布第5选区下降32%）','野火防范与消防安全','老年人服务与心理健康资金','环境保护与清洁海滩','政府问责与财政监督'],
       asian:'较为友好 — 支持面向移民的社区服务；橙县南部韩裔、华裔、越南裔社区不断壮大；无反移民记录'}},
  {init:'DD',p:'R',name:'Diane Dixon',asian:'na',inc:false,
   en:{edu:'University of Southern California (B.S. Honors, Political Science, 1973)',
       career:'CA Assembly District 72 (2022–present); Newport Beach City Councilmember (2014–2022); Mayor of Newport Beach (two terms); Fortune 300 corporate career; SCAG & OCCOG board member',
       issues:['Anti-corruption & government accountability','Tougher fentanyl dealer penalties','Taxpayer protection & fiscal conservatism','Reduce homelessness (alternative approach)','Environment (Newport Bay trash interceptor)'],
       asian:'Neutral — Newport Beach has significant Chinese & Korean communities; no documented specific outreach or opposition on Asian immigrant issues'},
   zh:{edu:'南加州大学（政治学优等理学士，1973年）',
       career:'加州第72选区议员（2022至今）；新港海滩市议员（2014–2022）；新港海滩市长（两届）；《财富》300强企业职业生涯；南加州政府协会及橙县政府委员会董事会成员',
       issues:['反腐败与政府问责','加大对芬太尼贩毒者的处罚力度','保护纳税人利益与财政保守主义','以不同方式应对无家可归问题','环保工作（新港湾垃圾拦截器）'],
       asian:'中立 — 新港海滩有大量华裔和韩裔社区；无记录的具体外联或关于亚裔移民议题的反对立场'}},
  {init:'LV',p:'N',name:'Lucy Vellema',asian:'na',inc:false,
   en:{career:'Running primarily to reform family court, probate court, and county Child Protective Services',
       issues:['Family court & probate reform','Child Protective Services oversight','Government accountability'],
       asian:'Neutral — single-issue reform campaign'},
   zh:{career:'主要以改革家庭法院、遗产法院及县儿童保护服务为竞选目标',
       issues:['家庭法院与遗产法院改革','儿童保护服务监督','政府问责'],
       asian:'中立 — 单一议题改革竞选'}},
 ],minor:[]},
];

function asianIcon(cls){return cls==='asian-yes'?'★':cls==='asian-mod'?'◐':'–';}
function initials(name){return name.split(' ').map(w=>w[0]).join('').slice(0,2).toUpperCase();}

function cardHTML(c, l, mini=false) {
  if (mini) {
    const pclass = pc(c.p);
    return `<div class="card minor-card">
      <div class="card-top">
        <div class="av av-${pclass}" style="width:30px;height:30px;font-size:10px">${initials(c.name)}</div>
        <div>
          <div class="cname">${c.name}</div>
          <div class="cdesig">${c.desig||''}</div>
          <div class="badges" style="margin-top:2px"><span class="bdg bdg-${pclass}">${pLabel(c.p,l)}</span></div>
        </div>
      </div>
    </div>`;
  }
  const cd = c[l];
  const pclass = pc(c.p);
  const incHtml = c.inc ? `<span class="bdg bdg-inc">${ui[l].inc}</span>` : '';
  const eduHtml = cd.edu ? `<div class="cs"><label>${ui[l].edu}</label><p>${cd.edu}</p></div>` : '';
  const careerHtml = cd.career ? `<div class="cs"><label>${ui[l].career}</label><p>${cd.career}</p></div>` : '';
  const issHtml = cd.issues ? `<div class="cs"><label>${ui[l].issues}</label><ul class="iss">${cd.issues.map(x=>`<li>${x}</li>`).join('')}</ul></div>` : '';
  return `<div class="card">
    <div class="card-top">
      <div class="av av-${pclass}">${c.init||initials(c.name)}</div>
      <div>
        <div class="cname">${c.name}</div>
        <div class="badges"><span class="bdg bdg-${pclass}">${pLabel(c.p,l)}</span>${incHtml}</div>
      </div>
    </div>
    ${eduHtml}${careerHtml}${issHtml}
    <div class="asian asian-${c.asian}"><span class="ico">${asianIcon('asian-'+c.asian)}</span><span>${cd.asian}</span></div>
  </div>`;
}

function buildAll() {
  const l = cur;
  document.getElementById('t-title').textContent = ui[l].title;
  document.getElementById('t-sub').textContent = ui[l].sub;
  document.getElementById('t-fnote').textContent = ui[l].fnote;

  // tabs
  const tabsEl = document.getElementById('race-tabs');
  const activeId = (document.querySelector('.race-panel.active') || {}).id;
  tabsEl.innerHTML = races.map((r,i) =>
    `<button class="rtab" id="tab-${r.id}" onclick="showRace('${r.id}')">${r[l].tab}</button>`
  ).join('');

  // panels
  const panelsEl = document.getElementById('panels');
  panelsEl.innerHTML = races.map((r,i) => {
    const d = r[l];
    const noteHtml = r.note ? `<div class="poll-note">📊 ${r.note[l]}</div>` : '';
    const leadCards = (r.leading||[]).map(c => cardHTML(c,l,false)).join('');
    const minorCards = (r.minor||[]).map(c => cardHTML(c,l,true)).join('');
    const minorSection = minorCards ? `<div class="section-hdr">${ui[l].all}</div><div class="cards minor">${minorCards}</div>` : '';
    const leadSection = leadCards ? `<div class="section-hdr" style="margin-top:0">${ui[l].leading}</div><div class="cards">${leadCards}</div>` : '';
    return `<div class="race-panel" id="panel-${r.id}">
      <div class="race-intro">${d.intro}</div>
      ${noteHtml}${leadSection}${minorSection}
    </div>`;
  }).join('');

  // restore or set first active
  const restoreId = activeId ? activeId.replace('panel-','') : races[0].id;
  showRace(restoreId);
}

function showRace(id) {
  document.querySelectorAll('.race-panel').forEach(p => p.classList.remove('active'));
  document.querySelectorAll('.rtab').forEach(t => t.classList.remove('active'));
  const p = document.getElementById('panel-'+id);
  const t = document.getElementById('tab-'+id);
  if(p) p.classList.add('active');
  if(t) t.classList.add('active');
}

function setLang(l) {
  cur = l;
  document.querySelectorAll('.lb').forEach(b =>
    b.classList.toggle('active', b.textContent.trim()===(l==='en'?'English':'中文')));
  buildAll();
}

buildAll();
</script>
</body>
</html>
