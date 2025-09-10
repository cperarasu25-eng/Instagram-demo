# Instagram-demo
This is demo-HTML login page for learning purpose 
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Instagram-Style Login</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      background: #fafafa;
      display: flex;
      justify-content: center;
      align-items: center;
      height: 100vh;
      margin: 0;
    }

    .login-container {
      background: #fff;
      border: 1px solid #dbdbdb;
      padding: 40px 30px;
      width: 350px;
      text-align: center;
    }

    .login-container h1 {
      font-family: 'Billabong', cursive;
      font-size: 48px;
      margin-bottom: 20px;
      color: #262626;
    }

    .input-box {
      width: 100%;
      margin-bottom: 10px;
    }

    .input-box input {
      width: 100%;
      padding: 10px;
      font-size: 14px;
      border: 1px solid #dbdbdb;
      border-radius: 4px;
      background: #fafafa;
    }

    .btn {
      width: 100%;
      padding: 10px;
      background: #3897f0;
      color: #fff;
      font-weight: bold;
      border: none;
      border-radius: 4px;
      cursor: pointer;
    }

    .btn:hover {
      background: #3183d6;
    }

    .divider {
      display: flex;
      align-items: center;
      margin: 15px 0;
    }

    .divider hr {
      flex: 1;
      border: none;
      border-top: 1px solid #dbdbdb;
    }

    .divider span {
      margin: 0 10px;
      color: #8e8e8e;
      font-size: 12px;
    }

    .footer {
      margin-top: 15px;
      font-size: 12px;
      color: #8e8e8e;
    }

    .footer a {
      text-decoration: none;
      color: #00376b;
      font-weight: bold;
    }
  </style>
</head>
<body>
  <div class="login-container">
    <h1>MyGram</h1>
    <form id="loginForm">
      <div class="input-box">
        <input type="text" id="username" placeholder="Phone number, username, or email" required>
      </div>
      <div class="input-box">
        <input type="password" id="password" placeholder="Password" required>
      </div>
      <button type="submit" class="btn">Log In</button>
    </form>

    <div class="divider">
      <hr><span>OR</span><hr>
    </div>

    <button class="btn" style="background:#1877f2;">Log in with Facebook</button>

    <div class="footer">
      <p>Don’t have an account? <a href="#">Sign up</a></p>
    </div>
  </div>

  <script>
    document.getElementById("loginForm").addEventListener("submit", function(e) {
      e.preventDefault();
      const user = document.getElementById("username").value;
      alert("Welcome, " + user + "! (This is just a demo.)");
    });
  </script>
</body>
</html>
