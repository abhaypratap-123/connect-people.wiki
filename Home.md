Welcome to the connect-people wiki!
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>CampusConnect</title>
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;600&display=swap" rel="stylesheet">
  <style>
    :root {
      --bg: #fafafa;
      --text: #222;
      --card: #fff;
    }

    body.dark {
      --bg: #1e1e1e;
      --text: #f0f0f0;
      --card: #2c2c2c;
    }

    * { box-sizing: border-box; margin: 0; padding: 0; }

    body {
      font-family: 'Inter', sans-serif;
      background: var(--bg);
      color: var(--text);
      transition: background 0.3s, color 0.3s;
    }

    header {
      padding: 16px;
      background: var(--card);
      box-shadow: 0 2px 5px rgba(0,0,0,0.1);
      display: flex;
      justify-content: space-between;
      align-items: center;
    }

    header h1 {
      font-size: 1.4rem;
      color: #4f46e5;
    }

    .toggle-btn {
      background: #4f46e5;
      color: white;
      padding: 6px 12px;
      border: none;
      border-radius: 6px;
      cursor: pointer;
    }

    .container {
      max-width: 600px;
      margin: 20px auto;
      padding: 0 15px;
    }

    .hidden {
      display: none;
    }

    .login-screen {
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      height: 90vh;
    }

    .login-screen input {
      padding: 10px;
      font-size: 1rem;
      margin: 10px 0;
      width: 80%;
      border-radius: 6px;
      border: 1px solid #ccc;
    }

    .login-screen button {
      background: #4f46e5;
      color: white;
      padding: 10px 20px;
      border: none;
      border-radius: 6px;
      font-weight: bold;
      cursor: pointer;
    }

    .post-box, .post, .profile-card {
      background: var(--card);
      border-radius: 12px;
      padding: 15px;
      margin-bottom: 20px;
      box-shadow: 0 2px 8px rgba(0,0,0,0.05);
    }

    textarea {
      width: 100%;
      padding: 10px;
      border-radius: 8px;
      border: 1px solid #ddd;
      font-size: 1rem;
      resize: none;
      margin-bottom: 10px;
      background: var(--bg);
      color: var(--text);
    }

    .btn {
      background: #4f46e5;
      color: white;
      padding: 10px 16px;
      border: none;
      border-radius: 8px;
      font-weight: bold;
      cursor: pointer;
    }

    .post .username {
      font-weight: bold;
    }

    .post .time {
      font-size: 0.8rem;
      color: gray;
      margin-top: 4px;
    }

    .icons {
      margin-top: 10px;
      font-size: 1.2rem;
      color: gray;
    }

    .profile-card img {
      width: 80px;
      border-radius: 50%;
      margin-bottom: 10px;
    }

    .profile-card h2 {
      font-size: 1.2rem;
    }

    .nav-tabs {
      display: flex;
      justify-content: space-around;
      margin: 20px 0;
    }

    .nav-tabs button {
      flex: 1;
      padding: 10px;
      border: none;
      background: #e5e5ff;
      cursor: pointer;
      font-weight: bold;
    }

    .nav-tabs button.active {
      background: #4f46e5;
      color: white;
    }
  </style>
</head>
<body>

  <div class="login-screen" id="loginScreen">
    <h1>CampusConnect</h1>
    <input type="text" id="usernameInput" placeholder="Enter your name..." />
    <button onclick="login()">Login</button>
  </div>

  <div id="app" class="hidden">
    <header>
      <h1>📸 CampusConnect</h1>
      <button class="toggle-btn" onclick="toggleMode()">🌙</button>
    </header>

    <div class="nav-tabs">
      <button class="active" onclick="showTab('feed')">Feed</button>
      <button onclick="showTab('profile')">Profile</button>
    </div>

    <div class="container">
      <!-- FEED -->
      <div id="feedTab">
        <div class="post-box">
          <h3>Create a Post</h3>
          <textarea id="postText" rows="3" placeholder="What's happening on campus?"></textarea>
          <button class="btn" onclick="addPost()">Post</button>
        </div>
        <div id="postsContainer"></div>
      </div>

      <!-- PROFILE -->
      <div id="profileTab" class="hidden">
        <div class="profile-card" id="profileCard">
          <img src="https://i.pravatar.cc/150?img=12" alt="User Avatar" />
          <h2 id="profileName">Student Name</h2>
          <p>📚 B.Tech CSE | 3rd Year</p>
          <p>🎓 College of Engineering</p>
        </div>
      </div>
    </div>
  </div>

  <script>
    let username = "";
    let darkMode = false;

    function login() {
      const input = document.getElementById("usernameInput");
      if (input.value.trim() !== "") {
        username = input.value.trim();
        document.getElementById("loginScreen").classList.add("hidden");
        document.getElementById("app").classList.remove("hidden");
        document.getElementById("profileName").textContent = username;
        loadPosts();
      }
    }

    function toggleMode() {
      document.body.classList.toggle("dark");
      darkMode = !darkMode;
    }

    function showTab(tab) {
      document.getElementById("feedTab").classList.add("hidden");
      document.getElementById("profileTab").classList.add("hidden");
      document.querySelectorAll(".nav-tabs button").forEach(btn => btn.classList.remove("active"));

      if (tab === "feed") {
        document.getElementById("feedTab").classList.remove("hidden");
        document.querySelectorAll(".nav-tabs button")[0].classList.add("active");
      } else {
        document.getElementById("profileTab").classList.remove("hidden");
        document.querySelectorAll(".nav-tabs button")[1].classList.add("active");
      }
    }

    function addPost() {
      const postText = document.getElementById("postText").value.trim();
      if (postText === "") return;

      const post = {
        user: username,
        text: postText,
        time: new Date().toLocaleTimeString()
      };

      let posts = JSON.parse(localStorage.getItem("posts") || "[]");
      posts.unshift(post);
      localStorage.setItem("posts", JSON.stringify(posts));
      document.getElementById("postText").value = "";
      loadPosts();
    }

    function loadPosts() {
      const container = document.getElementById("postsContainer");
      container.innerHTML = "";
      const posts = JSON.parse(localStorage.getItem("posts") || "[]");
      posts.forEach(p => {
        const div = document.createElement("div");
        div.className = "post";
        div.innerHTML = `
          <div class="username">${p.user}</div>
          <div class="time">${p.time}</div>
          <p style="margin-top: 8px;">${p.text}</p>
          <div class="icons">❤️ 💬 🔄</div>
        `;
        container.appendChild(div);
      });
    }
  </script>
</body>
</html>
