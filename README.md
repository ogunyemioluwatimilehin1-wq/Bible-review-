<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Church Bible Tracker</title>
<script src="https://cdn.tailwindcss.com"></script>
<link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700&display=swap" rel="stylesheet">

<!-- Firebase -->
<script src="https://www.gstatic.com/firebasejs/9.23.0/firebase-app-compat.js"></script>
<script src="https://www.gstatic.com/firebasejs/9.23.0/firebase-auth-compat.js"></script>
<script src="https://www.gstatic.com/firebasejs/9.23.0/firebase-firestore-compat.js"></script>

<style>
body { font-family: 'Inter', sans-serif; }
.hidden { display: none; }
textarea { resize: none; }
.progress-bar { transition: width 0.5s ease; }
</style>
</head>
<body class="bg-gray-50 min-h-screen p-4">

<h1 class="text-2xl font-bold mb-4">Church Bible Tracker</h1>

<!-- Registration Form -->
<div id="registerDiv" class="mb-6 bg-white p-4 rounded shadow">
  <h2 class="font-semibold mb-2">Register</h2>
  <input id="regName" type="text" placeholder="Your Name" class="border p-2 mb-2 w-full">
  <input id="regEmail" type="email" placeholder="Email" class="border p-2 mb-2 w-full">
  <input id="regPass" type="password" placeholder="Password" class="border p-2 mb-2 w-full">
  <button onclick="registerStudent()" class="bg-green-600 text-white px-4 py-2 rounded">Register</button>
</div>

<!-- Login Form -->
<div id="loginDiv" class="mb-6 bg-white p-4 rounded shadow">
  <h2 class="font-semibold mb-2">Login</h2>
  <input id="loginEmail" type="email" placeholder="Email" class="border p-2 mb-2 w-full">
  <input id="loginPass" type="password" placeholder="Password" class="border p-2 mb-2 w-full">
  <button onclick="loginStudent()" class="bg-blue-600 text-white px-4 py-2 rounded">Login</button>
</div>

<!-- Assignment + Reflection -->
<div id="assignmentDiv" class="hidden bg-white p-4 rounded shadow mb-6">
  <h2 class="font-semibold mb-2">Current Assignment</h2>
  <p id="chapterInfo" class="font-medium mb-2">Loading chapter...</p>
  <textarea id="reflectionText" placeholder="Write your reflection..." class="border p-2 mb-2 w-full h-24"></textarea>
  <p id="reflectionWarning" class="text-red-600 text-sm hidden mb-2">Reflection too short! Minimum 10 words.</p>
  <button onclick="submitReflectionJS()" class="bg-indigo-600 text-white px-4 py-2 rounded">Submit Reflection</button>

  <!-- Progress -->
  <div class="mt-4">
    <div class="flex justify-between text-sm mb-1">
      <span>Class Completion</span>
      <span id="progressPercent">0%</span>
    </div>
    <div class="h-2 bg-gray-200 rounded-full overflow-hidden">
      <div id="progressBar" class="h-full bg-indigo-500 progress-bar" style="width: 0%"></div>
    </div>
  </div>

  <!-- Missing Students -->
  <div class="mt-4 bg-red-50 p-3 rounded border border-red-200">
    <h3 class="font-semibold text-red-800 mb-2">Missing Students</h3>
    <ul id="missingList" class="text-sm text-red-700"></ul>
  </div>
</div>

<!-- Admin Dashboard -->
<div id="adminDiv" class="hidden bg-gray-100 p-4 rounded shadow">
  <h2 class="font-semibold mb-2">Admin Dashboard - All Student Submissions</h2>
  <div id="allSubmissions"></div>
</div>

<script>
  // 🔹 Firebase Config (replace with your Firebase project values)
  const firebaseConfig = {
    apiKey: "YOUR_API_KEY",
    authDomain: "YOUR_PROJECT_ID.firebaseapp.com",
    projectId: "YOUR_PROJECT_ID",
    storageBucket: "YOUR_PROJECT_ID.appspot.com",
    messagingSenderId: "YOUR_SENDER_ID",
    appId: "YOUR_APP_ID"
  };

  const app = firebase.initializeApp(firebaseConfig);
  const auth = firebase.auth();
  const db = firebase.firestore();

  let currentUserId = null;
  let chapters = [
    "Matthew 1","Matthew 2","Matthew 3","Matthew 4","Matthew 5",
    "Matthew 6","Matthew 7","Matthew 8","Matthew 9","Matthew 10",
    "Matthew 11","Matthew 12","Matthew 13","Matthew 14","Matthew 15",
    "Matthew 16","Matthew 17","Matthew 18","Matthew 19","Matthew 20",
    "Matthew 21","Matthew 22","Matthew 23","Matthew 24","Matthew 25",
    "Matthew 26","Matthew 27","Matthew 28"
  ];

  // 🔹 Auto Weekly Chapter
  function getCurrentWeekChapter() {
    const startDate = new Date("2026-01-01");
    const now = new Date();
    const diffWeeks = Math.floor((now - startDate)/(1000*60*60*24*7));
    return chapters[diffWeeks % chapters.length];
  }

  function updateChapterInfo() {
    document.getElementById('chapterInfo').innerText = getCurrentWeekChapter();
  }
  updateChapterInfo();

  // 🔹 Register
  function registerStudent() {
    const name = document.getElementById('regName').value;
    const email = document.getElementById('regEmail').value;
    const password = document.getElementById('regPass').value;
    if(!name||!email||!password) return alert("Fill all fields");

    auth.createUserWithEmailAndPassword(email,password)
      .then(userCredential=>{
        const user = userCredential.user;
        currentUserId=user.uid;
        db.collection("students").doc(user.uid).set({name,email,submissions:[]});
        alert("Registered!");
        showAssignment();
        refreshProgress();
      }).catch(err=>alert(err.message));
  }

  // 🔹 Login
  function loginStudent() {
    const email = document.getElementById('loginEmail').value;
    const password = document.getElementById('loginPass').value;
    if(!email||!password) return alert("Fill all fields");

    auth.signInWithEmailAndPassword(email,password)
      .then(userCredential=>{
        const user = userCredential.user;
        currentUserId=user.uid;
        alert("Login successful!");
        showAssignment();
        refreshProgress();
      }).catch(err=>alert(err.message));
  }

  function showAssignment(){
    document.getElementById('registerDiv').classList.add('hidden');
    document.getElementById('loginDiv').classList.add('hidden');
    document.getElementById('assignmentDiv').classList.remove('hidden');
    // optional admin dashboard
    auth.currentUser.getIdTokenResult().then(idTokenResult=>{
      if(idTokenResult.claims.admin){
        document.getElementById('adminDiv').classList.remove('hidden');
        showAdminView();
      }
    });
    updateChapterInfo();
  }

  // 🔹 Submit Reflection
  function submitReflectionJS(){
    const reflection = document.getElementById('reflectionText').value.trim();
    if(reflection.split(" ").length<10){
      document.getElementById('reflectionWarning').classList.remove('hidden');
      return;
    }else document.getElementById('reflectionWarning').classList.add('hidden');

    const studentRef = db.collection("students").doc(currentUserId);
    studentRef.update({
      submissions: firebase.firestore.FieldValue.arrayUnion({
        chapter: getCurrentWeekChapter(),
        reflection,
        timestamp: new Date()
      })
    }).then(()=>{alert("Saved!");document.getElementById('reflectionText').value="";refreshProgress();showAdminView();})
      .catch(err=>alert(err.message));
  }

  // 🔹 Admin View
  function showAdminView(){
    const container=document.getElementById('allSubmissions');
    container.innerHTML="";
    db.collection("students").get().then(snapshot=>{
      snapshot.forEach(doc=>{
        const data=doc.data();
        const div=document.createElement('div');
        div.classList.add('mb-3','p-2','border','rounded');
        div.innerHTML=`<strong>${data.name}</strong> (${data.email})<br>`+
        (data.submissions.length>0
          ? data.submissions.map(s=>`<em>${s.chapter}:</em> ${s.reflection}`).join("<br>")
          : "No submissions yet");
        container.appendChild(div);
      });
    });
  }

  // 🔹 Progress & Missing Students
  function refreshProgress(){
    const chapter=getCurrentWeekChapter();
    db.collection("students").get().then(snapshot=>{
      let done=0; const missing=[];
      snapshot.forEach(doc=>{
        const subs=doc.data().submissions;
        if(subs.some(s=>s.chapter===chapter)) done++; else missing.push(doc.data().name);
      });
      const percent=Math.round((done/snapshot.size)*100);
      document.getElementById('progressPercent').innerText=percent+"%";
      document.getElementById('progressBar').style.width=percent+"%";

      const missingList=document.getElementById('missingList');
      missingList.innerHTML="";
      missing.forEach(name=>{
        const li=document.createElement('li'); li.innerText=name;
        missingList.appendChild(li);
      });
    });
  }

  // Auto refresh progress every 10 sec
  setInterval(refreshProgress,10000);
</script>
</body>
</html>
