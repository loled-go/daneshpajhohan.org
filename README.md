<!DOCTYPE html>
<html lang="en" dir="ltr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Classroom Hub</title>
<style>
:root{--bg:#f4f6fb;--panel:#fff;--ink:#172033;--muted:#758099;--line:#e8ebf2;--primary:#635bdb;--soft:#efeeff;--green:#1d9b72;--orange:#d98a28;--red:#d9534f;--shadow:0 12px 35px #27345b0d}
*{box-sizing:border-box}body{margin:0;background:var(--bg);color:var(--ink);font:15px/1.5 Inter,ui-sans-serif,system-ui,-apple-system,Segoe UI,Tahoma,sans-serif}
html[lang=fa] body{font-family:Tahoma,"Segoe UI",system-ui,sans-serif}
button,input,select,textarea{font:inherit}button{cursor:pointer;border:0}
.app{display:grid;grid-template-columns:250px 1fr;min-height:100vh}
html[dir=rtl] .app{grid-template-columns:1fr 250px}
aside{background:#fff;border-right:1px solid var(--line);padding:26px 18px;display:flex;flex-direction:column;gap:28px}
html[dir=rtl] aside{border-right:0;border-left:1px solid var(--line)}
.brand{display:flex;align-items:center;gap:11px;padding:0 10px;font-weight:800;font-size:19px;letter-spacing:-.5px}
html[lang=fa] .brand{letter-spacing:0}
.logo{width:37px;height:37px;border-radius:12px;background:var(--primary);color:white;display:grid;place-items:center;font-weight:900;flex-shrink:0}
.nav-label{color:#a1a8b8;font-size:10px;font-weight:800;letter-spacing:1.5px;padding:0 12px;margin-bottom:8px}
nav{display:grid;gap:5px}.nav-btn{background:transparent;text-align:left;padding:11px 13px;border-radius:11px;color:#667087;display:flex;align-items:center;gap:12px;font-weight:600}
html[dir=rtl] .nav-btn{text-align:right}
.nav-btn.active,.nav-btn:hover{background:var(--soft);color:var(--primary)}.nav-btn span:first-child{width:20px;text-align:center;font-size:17px}
.side-note{margin-top:auto;background:#f7f6ff;padding:16px;border-radius:15px;color:#5f5a9c;font-size:12px}
.teacher-btn{width:100%;padding:12px;border-radius:12px;background:#fff3df;color:#8a5a12;font-weight:800;border:1px solid #ffe1b3;margin-top:10px}
.teacher-btn:hover{background:#ffe8c2}
body.teacher .teacher-btn{background:#1d9b72;color:#fff;border-color:#1d9b72}
.teacher-hint{font-size:11px;color:var(--muted);margin-top:8px;text-align:center}
main{padding:30px clamp(18px,4vw,48px);max-width:1500px;width:100%;margin:auto}
.topbar{display:flex;justify-content:space-between;align-items:center;gap:16px;margin-bottom:30px;flex-wrap:wrap}
.eyebrow{color:var(--muted);font-size:13px}.topbar h1{font-size:26px;letter-spacing:-.8px;margin:2px 0}
html[lang=fa] .topbar h1{letter-spacing:0}
.top-actions{display:flex;align-items:center;gap:12px;flex-wrap:wrap}
.lang-switch{display:flex;background:#fff;border:1px solid var(--line);border-radius:12px;padding:4px;gap:4px}
.lang-switch button{padding:7px 14px;border-radius:9px;font-weight:800;font-size:13px;background:transparent;color:var(--muted)}
.lang-switch button.active{background:var(--primary);color:#fff}
.profile{display:flex;align-items:center;gap:10px}.avatar{width:39px;height:39px;border-radius:50%;background:#ffe5cf;color:#9b5424;display:grid;place-items:center;font-weight:800}
.profile small{display:block;color:var(--muted)}
.teacher-badge{display:none;background:#e6f7f0;color:#16805d;font-size:11px;font-weight:800;padding:4px 10px;border-radius:20px}
body.teacher .teacher-badge{display:inline-block}
.page{display:none}.page.active{display:block}
.welcome{background:linear-gradient(115deg,#625bd7,#8b82f0);color:white;border-radius:20px;padding:25px 28px;display:flex;justify-content:space-between;align-items:center;gap:20px;box-shadow:var(--shadow);margin-bottom:22px}
.welcome h2{margin:0 0 5px;font-size:23px}.welcome p{margin:0;color:#e5e3ff}.welcome .date{font-size:13px;background:#ffffff20;padding:9px 13px;border-radius:10px;white-space:nowrap}
.stats{display:grid;grid-template-columns:repeat(4,1fr);gap:15px;margin-bottom:25px}
.stat,.panel,.item-card{background:var(--panel);border:1px solid var(--line);border-radius:16px;box-shadow:var(--shadow)}
.stat{padding:17px}.stat-top{display:flex;justify-content:space-between;color:var(--muted);font-size:12px}.stat strong{font-size:27px;display:block;margin-top:8px;letter-spacing:-1px}.stat-icon{background:var(--soft);color:var(--primary);width:32px;height:32px;border-radius:10px;display:grid;place-items:center}
.columns{display:grid;grid-template-columns:1.3fr 1fr;gap:18px}.panel{padding:20px;margin-bottom:18px}.panel-head{display:flex;justify-content:space-between;align-items:center;margin-bottom:15px;gap:10px;flex-wrap:wrap}.panel h3{margin:0;font-size:16px}.muted{color:var(--muted);font-size:12px}
.class-row,.task-row{display:flex;align-items:center;gap:13px;padding:13px 0;border-top:1px solid var(--line)}.class-row:first-of-type,.task-row:first-of-type{border-top:0}
.subject-icon{width:42px;height:42px;border-radius:13px;display:grid;place-items:center;font-size:18px;flex-shrink:0}.math{background:#fff0df}.science{background:#e8f7f2}.english{background:#eeedff}.history{background:#fff0f2}
.row-main{flex:1;min-width:0}.row-main strong{display:block;font-size:13px}.row-main small{color:var(--muted);font-size:11px}
.pill{font-size:10px;padding:5px 9px;border-radius:20px;background:#f1f2f7;color:#697287;white-space:nowrap}.pill.soon{background:#fff3df;color:#a86a17}.pill.done{background:#e6f7f0;color:#16805d}
.task-check{width:19px;height:19px;accent-color:var(--primary);flex-shrink:0}
.primary,.secondary,.icon-btn{padding:9px 13px;border-radius:10px;font-weight:700;font-size:12px}.primary{background:var(--primary);color:white}.primary:hover{background:#5149c8}.secondary{background:var(--soft);color:var(--primary)}
.icon-btn{background:#f1f2f7;color:#475069;padding:7px 10px}
.icon-btn.edit{background:#efeeff;color:var(--primary)}
.icon-btn.del{background:#fff0f0;color:var(--red)}
.row-actions{display:none;gap:6px}
body.teacher .row-actions{display:flex}
.teacher-only{display:none!important}
body.teacher .teacher-only{display:inline-flex!important}
body.teacher .teacher-only.block{display:block!important}
.card-actions{display:none;gap:6px;margin-top:12px}
body.teacher .card-actions{display:flex}
.student-note{display:block;background:#fff8ec;border:1px dashed #f0d9a8;color:#8a6d2b;padding:12px 16px;border-radius:12px;font-size:13px;margin-bottom:16px}
body.teacher .student-note{display:none}
.list-tools{display:flex;gap:10px;flex-wrap:wrap;margin-bottom:16px}.field{border:1px solid var(--line);background:#fff;border-radius:10px;padding:10px 12px;color:var(--ink);outline:none}.field:focus{border-color:var(--primary)}
.search{min-width:220px;flex:1}.cards{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:14px}.item-card{padding:18px}.item-card h3{margin:9px 0 4px;font-size:16px}.item-card p{margin:0;color:var(--muted);font-size:12px}.item-card .card-foot{display:flex;justify-content:space-between;align-items:center;margin-top:17px;gap:8px;flex-wrap:wrap}
.empty{padding:30px;text-align:center;color:var(--muted);background:#fff;border:1px dashed #dfe3ed;border-radius:14px}
.modal-backdrop{display:none;position:fixed;inset:0;background:#11182b80;z-index:5;align-items:center;justify-content:center;padding:18px}.modal-backdrop.show{display:flex}
.modal{background:white;border-radius:18px;padding:23px;width:min(460px,100%);box-shadow:0 20px 70px #0003}.modal h2{margin:0 0 17px;font-size:19px}.form-grid{display:grid;gap:11px}.form-grid label{font-size:12px;font-weight:700;color:#687188}.form-grid input,.form-grid select,.form-grid textarea{width:100%;margin-top:5px}
html[lang=fa] .form-grid label{text-align:right}
.modal-actions{display:flex;justify-content:flex-end;gap:8px;margin-top:17px}
html[dir=rtl] .modal-actions{justify-content:flex-start}
.error{color:var(--red);font-size:13px;font-weight:700;display:none;margin-top:8px}
.pass-icon{font-size:34px;text-align:center;margin-bottom:6px}
@media(max-width:850px){.app{grid-template-columns:1fr}html[dir=rtl] .app{grid-template-columns:1fr}aside{position:sticky;top:0;z-index:3;padding:10px 14px;border-right:0;border-bottom:1px solid var(--line);flex-direction:row;align-items:center;gap:14px}html[dir=rtl] aside{border-left:0}.brand{padding:0}.brand .brand-name{display:none}nav{display:flex;overflow:auto;gap:4px;flex:1}.nav-label,.side-note,.teacher-hint{display:none}.nav-btn{padding:9px 11px;white-space:nowrap}.nav-btn span:last-child{display:none}.teacher-btn{width:auto;margin-top:0;padding:9px 11px;white-space:nowrap}main{padding-top:22px}.stats{grid-template-columns:repeat(2,1fr)}}
@media(max-width:600px){.topbar h1{font-size:22px}.profile .profile-text{display:none}.welcome{padding:20px;align-items:flex-start;flex-direction:column}.columns{grid-template-columns:1fr}.cards{grid-template-columns:1fr}.stat{padding:14px}.stat strong{font-size:24px}}
</style>
</head>
<body>
<div class="app">
<aside>
  <div class="brand"><div class="logo">C</div><span class="brand-name" data-i18n="brand">Classroom Hub</span></div>
  <div style="flex:1">
    <div class="nav-label" data-i18n="workspace">WORKSPACE</div>
    <nav>
      <button class="nav-btn active" data-page="dashboard"><span>⌂</span><span data-i18n="dashboard">Dashboard</span></button>
      <button class="nav-btn" data-page="classes"><span>▤</span><span data-i18n="myClasses">My classes</span></button>
      <button class="nav-btn" data-page="homework"><span>✓</span><span data-i18n="homework">Homework</span></button>
      <button class="nav-btn" data-page="calendar"><span>▦</span><span data-i18n="schedule">Schedule</span></button>
    </nav>
  </div>
  <div>
    <div class="side-note"><strong data-i18n="stayOnTrack">Stay on track.</strong><br><span data-i18n="stayText">Keep your classes and assignments organised in one place.</span></div>
    <button class="teacher-btn" id="teacher-btn" onclick="teacherBtnClick()">👩‍🏫 <span data-i18n="teacherMode">Teacher Mode</span></button>
    <div class="teacher-hint" id="teacher-hint" data-i18n="teacherHint">Tap to unlock editing</div>
  </div>
</aside>
<main>
  <header class="topbar">
    <div><div class="eyebrow" data-i18n="studentWorkspace">STUDENT WORKSPACE</div><h1 id="page-title">Dashboard</h1><span class="teacher-badge" data-i18n="teacherActive">✓ Teacher Mode Active — you can add &amp; edit</span></div>
    <div class="top-actions">
      <div class="lang-switch">
        <button id="lang-en" onclick="setLang('en')">EN</button>
        <button id="lang-fa" onclick="setLang('fa')">فارسی</button>
      </div>
      <div class="profile"><div class="avatar">S</div><div class="profile-text"><strong data-i18n="student">Student</strong><small data-i18n="myWorkspace">My workspace</small></div></div>
    </div>
  </header>

  <div class="student-note" data-i18n="studentNote">🔒 You are in Student Mode. Use “Teacher Mode” in the sidebar (password required) to add or edit classes and homework.</div>

  <section class="page active" id="dashboard">
    <div class="welcome"><div><h2 data-i18n="welcomeBack">Welcome back!</h2><p data-i18n="welcomeSub">Here’s what’s happening with your schoolwork.</p></div><div class="date" id="today"></div></div>
    <div class="stats">
      <div class="stat"><div class="stat-top"><span data-i18n="myClassesStat">My classes</span> <span class="stat-icon">▤</span></div><strong id="stat-classes">3</strong></div>
      <div class="stat"><div class="stat-top"><span data-i18n="pendingHw">Pending homework</span> <span class="stat-icon">✎</span></div><strong id="stat-pending">2</strong></div>
      <div class="stat"><div class="stat-top"><span data-i18n="completed">Completed</span> <span class="stat-icon">✓</span></div><strong id="stat-done">1</strong></div>
      <div class="stat"><div class="stat-top"><span data-i18n="nextClass">Next class</span> <span class="stat-icon">◷</span></div><strong style="font-size:19px;margin-top:13px" id="stat-next">10:30 AM</strong></div>
    </div>
    <div class="columns">
      <div class="panel"><div class="panel-head"><h3 data-i18n="upcomingClasses">Upcoming classes</h3><button class="secondary" onclick="showPage('classes')" data-i18n="viewAll">View all</button></div><div id="dash-classes"></div></div>
      <div class="panel"><div class="panel-head"><h3 data-i18n="homeworkToDo">Homework to do</h3><button class="secondary" onclick="showPage('homework')" data-i18n="viewAll2">View all</button></div><div id="dash-tasks"></div></div>
    </div>
  </section>

  <section class="page" id="classes">
    <div class="panel-head"><div><h3 data-i18n="myClasses2">My classes</h3><div class="muted" data-i18n="yourLessons">Your online lessons and class links</div></div><button class="primary teacher-only" onclick="openModal('class')">+ <span data-i18n="addClass">Add class</span></button></div>
    <div class="list-tools"><input class="field search" id="class-search" data-i18n-ph="searchClasses" placeholder="Search classes..." oninput="renderClasses()"></div>
    <div class="cards" id="class-cards"></div>
  </section>

  <section class="page" id="homework">
    <div class="panel-head"><div><h3 data-i18n="homework2">Homework</h3><div class="muted" data-i18n="trackAssignments">Track assignments and due dates</div></div><button class="primary teacher-only" onclick="openModal('task')">+ <span data-i18n="addHomework">Add homework</span></button></div>
    <div class="list-tools"><input class="field search" id="task-search" data-i18n-ph="searchHomework" placeholder="Search homework..." oninput="renderTasks()"><select class="field" id="task-filter" onchange="renderTasks()"><option value="all" data-i18n="allAssignments">All assignments</option><option value="pending" data-i18n="pending">Pending</option><option value="done" data-i18n="doneOpt">Completed</option></select></div>
    <div class="cards" id="task-cards"></div>
  </section>

  <section class="page" id="calendar">
    <div class="panel"><div class="panel-head"><div><h3 data-i18n="weeklySchedule">Weekly schedule</h3><div class="muted" data-i18n="simpleOverview">A simple overview of your class timetable</div></div></div><div id="schedule-list"></div></div>
  </section>
</main>
</div>

<!-- Edit / Add Modal -->
<div class="modal-backdrop" id="modal">
 <div class="modal">
  <h2 id="modal-title">Add item</h2>
  <form id="item-form">
   <div class="form-grid" id="form-fields"></div>
   <div class="modal-actions"><button type="button" class="secondary" onclick="closeModal()" data-i18n="cancel">Cancel</button><button class="primary" type="submit" data-i18n="save">Save</button></div>
  </form>
 </div>
</div>

<!-- Teacher Password Modal -->
<div class="modal-backdrop" id="pass-modal">
 <div class="modal" style="width:min(380px,100%)">
  <div class="pass-icon">🔐</div>
  <h2 style="text-align:center" data-i18n="teacherModeTitle">Teacher Mode</h2>
  <p class="muted" style="text-align:center;margin-top:-8px" data-i18n="enterPassword">Enter the teacher password to add and edit classes &amp; homework.</p>
  <form id="pass-form">
   <div class="form-grid">
     <label><span data-i18n="password">Password</span><input class="field" id="teacher-pass" type="password" autocomplete="off" placeholder="••••••••"></label>
   </div>
   <div class="error" id="pass-error"></div>
   <div class="modal-actions" style="justify-content:center">
     <button type="button" class="secondary" onclick="closePassModal()" data-i18n="cancel2">Cancel</button>
     <button class="primary" type="submit">🔓 <span data-i18n="unlock">Unlock</span></button>
   </div>
  </form>
 </div>
</div>

<script>
const TEACHER_PASSWORD="teacherishere";
const T={
en:{brand:"Classroom Hub",workspace:"WORKSPACE",dashboard:"Dashboard",myClasses:"My classes",homework:"Homework",schedule:"Schedule",stayOnTrack:"Stay on track.",stayText:"Keep your classes and assignments organised in one place.",teacherMode:"Teacher Mode",teacherHint:"Tap to unlock editing",teacherActive:"✓ Teacher Mode Active — you can add & edit",studentWorkspace:"STUDENT WORKSPACE",student:"Student",myWorkspace:"My workspace",studentNote:"🔒 You are in Student Mode. Use “Teacher Mode” in the sidebar (password required) to add or edit classes and homework.",welcomeBack:"Welcome back!",welcomeSub:"Here’s what’s happening with your schoolwork.",myClassesStat:"My classes",pendingHw:"Pending homework",completed:"Completed",nextClass:"Next class",upcomingClasses:"Upcoming classes",homeworkToDo:"Homework to do",viewAll:"View all",viewAll2:"View all",myClasses2:"My classes",yourLessons:"Your online lessons and class links",addClass:"Add class",homework2:"Homework",trackAssignments:"Track assignments and due dates",addHomework:"Add homework",searchClasses:"Search classes...",searchHomework:"Search homework...",allAssignments:"All assignments",pending:"Pending",doneOpt:"Completed",weeklySchedule:"Weekly schedule",simpleOverview:"A simple overview of your class timetable",cancel:"Cancel",cancel2:"Cancel",save:"Save",teacherModeTitle:"Teacher Mode",enterPassword:"Enter the teacher password to add and edit classes & homework.",password:"Password",unlock:"Unlock",wrongPass:"Wrong password. Please try again.",teacherOn:"Teacher Mode is ON. Tap again to turn it off.",teacherOff:"Teacher Mode turned off.",addAClass:"Add a class",editClass:"Edit class",addHomeworkTitle:"Add homework",editHomework:"Edit homework",className:"Class name",teacherName:"Teacher",day:"Day",time:"Time",meetingLink:"Meeting link",roomPlatform:"Room / platform",assignmentTitle:"Assignment title",subject:"Subject",dueDate:"Due date",instructions:"Instructions",edit:"✏️ Edit",del:"🗑 Delete",joinClass:"Join class ↗",join:"Join ↗",due:"Due",toDo:"To do",done:"Done",pendingPill:"Pending",completedPill:"Completed",noDue:"No due date",noClassesYet:"No classes yet. Add your first class.",allCaughtUp:"You’re all caught up!",noMatchingClasses:"No matching classes found.",noAssignmentsMatch:"No assignments match this filter.",noClassesScheduled:"No classes scheduled",confirmDelete:"Delete this item? This cannot be undone.",placeholderPass:"••••••••",monday:"Monday",tuesday:"Tuesday",wednesday:"Wednesday",thursday:"Thursday",friday:"Friday",online:"Online",logout:"👩‍🏫 Teacher Mode ✓ — Tap to exit"},
fa:{brand:"مرکز کلاس درس",workspace:"فضای کاری",dashboard:"داشبورد",myClasses:"کلاس‌های من",homework:"تکالیف",schedule:"برنامه",stayOnTrack:"همیشه در مسیر بمان.",stayText:"کلاس‌ها و تکالیف خود را در یک جا مرتب نگه دارید.",teacherMode:"حالت معلم",teacherHint:"برای فعال‌سازی ویرایش ضربه بزنید",teacherActive:"✓ حالت معلم فعال است — می‌توانید اضافه و ویرایش کنید",studentWorkspace:"فضای کاری دانش‌آموز",student:"دانش‌آموز",myWorkspace:"فضای کاری من",studentNote:"🔒 شما در حالت دانش‌آموز هستید. برای افزودن یا ویرایش کلاس‌ها و تکالیف، از نوار کناری «حالت معلم» را فعال کنید (رمز لازم است).",welcomeBack:"خوش برگشتی!",welcomeSub:"اینجا آخرین وضعیت تکالیف و کلاس‌های شماست.",myClassesStat:"کلاس‌های من",pendingHw:"تکالیف باقی‌مانده",completed:"انجام‌شده",nextClass:"کلاس بعدی",upcomingClasses:"کلاس‌های پیش‌رو",homeworkToDo:"تکالیف انجام‌نشده",viewAll:"مشاهده همه",viewAll2:"مشاهده همه",myClasses2:"کلاس‌های من",yourLessons:"درس‌های آنلاین و لینک کلاس‌های شما",addClass:"افزودن کلاس",homework2:"تکالیف",trackAssignments:"پیگیری تکالیف و مهلت تحویل",addHomework:"افزودن تکلیف",searchClasses:"جستجوی کلاس‌ها...",searchHomework:"جستجوی تکالیف...",allAssignments:"همه تکالیف",pending:"انجام‌نشده",doneOpt:"انجام‌شده",weeklySchedule:"برنامه هفتگی",simpleOverview:"نمای ساده‌ای از جدول کلاس‌های شما",cancel:"لغو",cancel2:"لغو",save:"ذخیره",teacherModeTitle:"حالت معلم",enterPassword:"رمز معلم را وارد کنید تا بتوانید کلاس و تکلیف اضافه و ویرایش کنید.",password:"رمز عبور",unlock:"باز کردن قفل",wrongPass:"رمز اشتباه است. دوباره تلاش کنید.",teacherOn:"حالت معلم فعال شد. برای خاموش کردن دوباره ضربه بزنید.",teacherOff:"حالت معلم خاموش شد.",addAClass:"افزودن کلاس",editClass:"ویرایش کلاس",addHomeworkTitle:"افزودن تکلیف",editHomework:"ویرایش تکلیف",className:"نام کلاس",teacherName:"نام معلم",day:"روز",time:"ساعت",meetingLink:"لینک جلسه",roomPlatform:"اتاق / پلتفرم",assignmentTitle:"عنوان تکلیف",subject:"درس",dueDate:"مهلت تحویل",instructions:"دستورالعمل",edit:"✏️ ویرایش",del:"🗑 حذف",joinClass:"ورود به کلاس ↗",join:"ورود ↗",due:"مهلت",toDo:"انجام‌نشده",done:"انجام شد",pendingPill:"در انتظار",completedPill:"انجام‌شده",noDue:"بدون مهلت",noClassesYet:"هنوز کلاسی وجود ندارد. اولین کلاس را اضافه کنید.",allCaughtUp:"همه تکالیف انجام شده است!",noMatchingClasses:"کلاس منطبقی پیدا نشد.",noAssignmentsMatch:"تکلیفی با این فیلتر مطابقت ندارد.",noClassesScheduled:"کلاسی برنامه‌ریزی نشده است",confirmDelete:"این مورد حذف شود؟ این عمل قابل بازگشت نیست.",placeholderPass:"••••••••",monday:"دوشنبه",tuesday:"سه‌شنبه",wednesday:"چهارشنبه",thursday:"پنجشنبه",friday:"جمعه",online:"آنلاین",logout:"👩‍🏫 حالت معلم فعال ✓ — برای خروج ضربه بزنید"}
};
const DAYS=["Monday","Tuesday","Wednesday","Thursday","Friday"];
const initialClasses=[
{id:1,name:"Mathematics",teacher:"Mr. Anderson",time:"10:30 AM",day:"Monday",room:"Room 204",link:"https://meet.google.com/",kind:"math",emoji:"∑"},
{id:2,name:"Science",teacher:"Ms. Taylor",time:"12:00 PM",day:"Monday",room:"Online classroom",link:"https://meet.google.com/",kind:"science",emoji:"⚗"},
{id:3,name:"English",teacher:"Mrs. Wilson",time:"9:00 AM",day:"Tuesday",room:"Room 108",link:"https://meet.google.com/",kind:"english",emoji:"A"}
];
const initialTasks=[
{id:1,title:"Algebra worksheet",subject:"Mathematics",due:"2026-12-21",details:"Complete questions 1–12.",done:false},
{id:2,title:"Science chapter notes",subject:"Science",due:"2026-12-22",details:"Summarise the key ideas from this chapter.",done:false},
{id:3,title:"Reading response",subject:"English",due:"2026-12-17",details:"Write a short response to the assigned reading.",done:true}
];
let lang=localStorage.getItem("ch_lang")||"en";
let teacherMode=sessionStorage.getItem("ch_teacher")==="1";
let classes=JSON.parse(localStorage.getItem("ch_classes")||"null")||initialClasses;
let tasks=JSON.parse(localStorage.getItem("ch_tasks")||"null")||initialTasks;
let modalType="class", editingId=null, currentPage="dashboard";
const t=k=>(T[lang]&&T[lang][k])||k;
const dayLabel=d=>{const m={Monday:t("monday"),Tuesday:t("tuesday"),Wednesday:t("wednesday"),Thursday:t("thursday"),Friday:t("friday")};return m[d]||d};
const save=()=>{localStorage.setItem("ch_classes",JSON.stringify(classes));localStorage.setItem("ch_tasks",JSON.stringify(tasks))};
const esc=s=>String(s??"").replace(/[&<>"']/g,c=>({"&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;","'":"&#39;"}[c]));
function locale(){return lang==="fa"?"fa-IR":"en-US"}
function showPage(id){currentPage=id;document.querySelectorAll(".page").forEach(p=>p.classList.toggle("active",p.id===id));document.querySelectorAll(".nav-btn").forEach(b=>b.classList.toggle("active",b.dataset.page===id));document.getElementById("page-title").textContent=({dashboard:t("dashboard"),classes:t("myClasses"),homework:t("homework"),calendar:t("schedule")})[id];}
document.querySelectorAll(".nav-btn").forEach(b=>b.addEventListener("click",()=>showPage(b.dataset.page)));
function dateLabel(d){if(!d)return t("noDue");return new Date(d+"T12:00:00").toLocaleDateString(locale(),{month:"short",day:"numeric"})}
function teacherBtnsHTML(type,id){if(!teacherMode)return"";return `<span class="row-actions"><button class="icon-btn edit" onclick="${type==='class'?'editClass':'editTask'}(${id})">${t("edit")}</button><button class="icon-btn del" onclick="${type==='class'?'deleteClass':'deleteTask'}(${id})">${t("del")}</button></span>`}
function classRow(c){return `<div class="class-row"><div class="subject-icon ${esc(c.kind||"math")}">${esc(c.emoji||"📘")}</div><div class="row-main"><strong>${esc(c.name)}</strong><small>${esc(c.teacher)} · ${dayLabel(c.day)} · ${esc(c.time)}</small></div>${teacherBtnsHTML('class',c.id)}<a class="pill soon" href="${esc(c.link||"#")}" target="_blank" rel="noopener">${t("joinClass")}</a></div>`}
function taskRow(tk){return `<div class="task-row"><input class="task-check" type="checkbox" ${tk.done?"checked":""} onchange="toggleTask(${tk.id})"><div class="row-main"><strong style="${tk.done?"text-decoration:line-through;color:#9aa1af":""}">${esc(tk.title)}</strong><small>${esc(tk.subject)} · ${t("due")} ${dateLabel(tk.due)}</small></div>${teacherBtnsHTML('task',tk.id)}<span class="pill ${tk.done?"done":"soon"}">${tk.done?t("done"):t("toDo")}</span></div>`}
function renderDashboard(){
document.getElementById("stat-classes").textContent=classes.length;
document.getElementById("stat-pending").textContent=tasks.filter(x=>!x.done).length;
document.getElementById("stat-done").textContent=tasks.filter(x=>x.done).length;
document.getElementById("stat-next").textContent=classes[0]?.time||"—";
document.getElementById("dash-classes").innerHTML=classes.slice(0,3).map(classRow).join("")||`<div class="empty">${t("noClassesYet")}</div>`;
document.getElementById("dash-tasks").innerHTML=tasks.filter(x=>!x.done).slice(0,4).map(taskRow).join("")||`<div class="empty">${t("allCaughtUp")}</div>`;
document.getElementById("today").textContent=new Date().toLocaleDateString(locale(),{weekday:"long",month:"long",day:"numeric"});
}
function renderClasses(){let q=(document.getElementById("class-search")?.value||"").toLowerCase();let list=classes.filter(c=>(c.name+" "+c.teacher).toLowerCase().includes(q));document.getElementById("class-cards").innerHTML=list.map(c=>`<article class="item-card"><div class="subject-icon ${esc(c.kind||"math")}">${esc(c.emoji||"📘")}</div><h3>${esc(c.name)}</h3><p>${esc(c.teacher)} · ${esc(c.room||t("online"))}</p><div class="card-foot"><span class="pill">${dayLabel(c.day)} · ${esc(c.time)}</span><a class="primary" style="text-decoration:none" href="${esc(c.link||"#")}" target="_blank" rel="noopener">${t("join")}</a></div>${teacherMode?`<div class="card-actions"><button class="icon-btn edit" onclick="editClass(${c.id})">${t("edit")}</button><button class="icon-btn del" onclick="deleteClass(${c.id})">${t("del")}</button></div>`:""}</article>`).join("")||`<div class="empty">${t("noMatchingClasses")}</div>`}
function renderTasks(){let q=(document.getElementById("task-search")?.value||"").toLowerCase(),f=document.getElementById("task-filter")?.value||"all";let list=tasks.filter(x=>(x.title+" "+x.subject).toLowerCase().includes(q)&&(f==="all"||(f==="done"?x.done:!x.done)));document.getElementById("task-cards").innerHTML=list.map(x=>`<article class="item-card"><div style="display:flex;justify-content:space-between;gap:8px"><span class="pill">${esc(x.subject)}</span><span class="pill ${x.done?"done":"soon"}">${x.done?t("completedPill"):t("pendingPill")}</span></div><h3>${esc(x.title)}</h3><p>${esc(x.details||"")}</p><div class="card-foot"><span class="muted">${t("due")} ${dateLabel(x.due)}</span><label class="muted"><input type="checkbox" ${x.done?"checked":""} onchange="toggleTask(${x.id})"> ${t("done")}</label></div>${teacherMode?`<div class="card-actions"><button class="icon-btn edit" onclick="editTask(${x.id})">${t("edit")}</button><button class="icon-btn del" onclick="deleteTask(${x.id})">${t("del")}</button></div>`:""}</article>`).join("")||`<div class="empty">${t("noAssignmentsMatch")}</div>`}
function renderSchedule(){document.getElementById("schedule-list").innerHTML=DAYS.map(day=>{let dayClasses=classes.filter(c=>c.day===day);return `<div style="padding:13px 0;border-top:1px solid var(--line)"><strong>${dayLabel(day)}</strong>${dayClasses.length?dayClasses.map(classRow).join(""):`<div class="muted" style="padding:8px 0">${t("noClassesScheduled")}</div>`}</div>`}).join("")}
function toggleTask(id){let x=tasks.find(v=>v.id===id);if(x)x.done=!x.done;save();renderAll()}
function deleteClass(id){if(!teacherMode)return;if(!confirm(t("confirmDelete")))return;classes=classes.filter(c=>c.id!==id);save();renderAll()}
function deleteTask(id){if(!teacherMode)return;if(!confirm(t("confirmDelete")))return;tasks=tasks.filter(x=>x.id!==id);save();renderAll()}
function toTimeInput(v){if(!v)return"";let m=String(v).trim().match(/^(\d{1,2}):(\d{2})\s*(AM|PM)?$/i);if(!m)return v;let h=+m[1],ap=(m[3]||"").toUpperCase();if(ap==="PM"&&h<12)h+=12;if(ap==="AM"&&h===12)h=0;return String(h).padStart(2,"0")+":"+m[2]}
function openModal(type,item=null){
 if(!teacherMode){openPassModal();return}
 modalType=type; editingId=item?item.id:null;
 document.getElementById("modal-title").textContent=type==="class"?(item?t("editClass"):t("addAClass")):(item?t("editHomework"):t("addHomeworkTitle"));
 if(type==="class"){
  const c=item||{};
  document.getElementById("form-fields").innerHTML=`
<label>${t("className")}<input class="field" name="name" required value="${esc(c.name||"")}" placeholder="e.g. Mathematics"></label>
<label>${t("teacherName")}<input class="field" name="teacher" required value="${esc(c.teacher||"")}" placeholder="Teacher's name"></label>
<label>${t("day")}<select class="field" name="day">${DAYS.map(d=>`<option ${c.day===d?"selected":""}>${d}</option>`).join("")}</select></label>
<label>${t("time")}<input class="field" name="time" type="time" required value="${esc(toTimeInput(c.time||""))}"></label>
<label>${t("meetingLink")}<input class="field" name="link" type="url" value="${esc(c.link||"")}" placeholder="https://..."></label>
<label>${t("roomPlatform")}<input class="field" name="room" value="${esc(c.room||"")}" placeholder="e.g. Google Meet"></label>`;
 }else{
  const x=item||{};
  document.getElementById("form-fields").innerHTML=`
<label>${t("assignmentTitle")}<input class="field" name="title" required value="${esc(x.title||"")}" placeholder="e.g. Chapter 4 exercises"></label>
<label>${t("subject")}<input class="field" name="subject" required value="${esc(x.subject||"")}" placeholder="e.g. Science"></label>
<label>${t("dueDate")}<input class="field" name="due" type="date" value="${esc(x.due||"")}"></label>
<label>${t("instructions")}<textarea class="field" name="details" rows="3" placeholder="What needs to be done?">${esc(x.details||"")}</textarea></label>`;
 }
 document.getElementById("modal").classList.add("show");
}
function editClass(id){let c=classes.find(x=>x.id===id);if(c)openModal("class",c)}
function editTask(id){let x=tasks.find(v=>v.id===id);if(x)openModal("task",x)}
function closeModal(){document.getElementById("modal").classList.remove("show");editingId=null}
document.getElementById("item-form").addEventListener("submit",e=>{
 e.preventDefault();let d=Object.fromEntries(new FormData(e.target));
 if(modalType==="class"){
   if(editingId){let c=classes.find(x=>x.id===editingId);if(c)Object.assign(c,d);}
   else classes.push({...d,id:Date.now(),kind:"math",emoji:"📘"});
 }else{
   if(editingId){let x=tasks.find(v=>v.id===editingId);if(x)Object.assign(x,d);}
   else tasks.push({...d,id:Date.now(),done:false});
 }
 save();closeModal();e.target.reset();renderAll();
});
document.getElementById("modal").addEventListener("click",e=>{if(e.target.id==="modal")closeModal()});
/* Teacher mode */
function applyTeacherUI(){
 document.body.classList.toggle("teacher",teacherMode);
 const btn=document.getElementById("teacher-btn");
 btn.innerHTML=teacherMode?esc(t("logout")):`👩‍🏫 <span>${esc(t("teacherMode"))}</span>`;
 document.getElementById("teacher-hint").textContent=teacherMode?t("teacherOn"):t("teacherHint");
}
function setTeacher(on){teacherMode=on;if(on)sessionStorage.setItem("ch_teacher","1");else sessionStorage.removeItem("ch_teacher");applyTeacherUI();renderAll()}
function teacherBtnClick(){if(teacherMode){setTeacher(false)}else{openPassModal()}}
function openPassModal(){document.getElementById("pass-modal").classList.add("show");document.getElementById("pass-error").style.display="none";setTimeout(()=>document.getElementById("teacher-pass").focus(),50)}
function closePassModal(){document.getElementById("pass-modal").classList.remove("show");document.getElementById("teacher-pass").value=""}
document.getElementById("pass-modal").addEventListener("click",e=>{if(e.target.id==="pass-modal")closePassModal()});
document.getElementById("pass-form").addEventListener("submit",e=>{
 e.preventDefault();
 const v=document.getElementById("teacher-pass").value;
 if(v===TEACHER_PASSWORD){closePassModal();setTeacher(true)}
 else{const er=document.getElementById("pass-error");er.textContent=t("wrongPass");er.style.display="block"}
});
/* Language */
function setLang(l){
 lang=l;localStorage.setItem("ch_lang",l);
 document.documentElement.lang=l;document.documentElement.dir=(l==="fa"?"rtl":"ltr");
 document.title=l==="fa"?"مرکز کلاس درس":"Classroom Hub";
 document.querySelectorAll("[data-i18n]").forEach(el=>{const k=el.dataset.i18n;if(T[l][k])el.textContent=T[l][k]});
 document.querySelectorAll("[data-i18n-ph]").forEach(el=>{const k=el.dataset.i18nPh;if(T[l][k])el.placeholder=T[l][k]});
 document.getElementById("lang-en").classList.toggle("active",l==="en");
 document.getElementById("lang-fa").classList.toggle("active",l==="fa");
 const p=document.getElementById("teacher-pass");if(p)p.placeholder=t("placeholderPass");
 applyTeacherUI();showPage(currentPage);renderAll();
}
function renderAll(){renderDashboard();renderClasses();renderTasks();renderSchedule()}
setLang(lang||"en");
</script>
</body>
</html>
