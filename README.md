# CSS-Day-9
<!DOCTYPE html>
<html>
<head>
  <title>Float and Clear Layout</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      background: #f2f2f2;
      padding: 20px;
    }

    /* Profile Card */
    .card {
      background: white;
      padding: 15px;
      margin-bottom: 20px;
      border-radius: 5px;
      overflow: hidden; /* clearfix for floated image */
    }

    .avatar {
      float: left;
      width: 80px;
      height: 80px;
      border-radius: 50%;
      margin-right: 15px;
    }

    /* Two Box Container */
    .container {
      background: #ddd;
      padding: 10px;
    }

    .container::after {
      content: "";
      display: block;
      clear: both; /* clearfix */
    }

    .left-box {
      float: left;
      width: 45%;
      background: #4caf50;
      color: white;
      padding: 20px;
      box-sizing: border-box;
    }

    .right-box {
      float: right;
      width: 45%;
      background: #2196f3;
      color: white;
      padding: 20px;
      box-sizing: border-box;
    }

    /* Footer */
    .footer {
      background: black;
      color: white;
      text-align: center;
      padding: 10px;
      margin-top: 20px;
      clear: both; /* stays below floated boxes */
    }
  </style>
</head>

<body>

  <!-- Profile Card -->
  <div class="card">
    <img class="avatar" src="https://via.placeholder.com/80" alt="Avatar">
    <p><strong>Hello!</strong> My name is Nitish. I love building web projects with CSS and JavaScript.</p>
  </div>

  <!-- Two Float Boxes -->
  <div class="container">
    <div class="left-box">Left Box</div>
    <div class="right-box">Right Box</div>
  </div>

  <!-- Footer -->
  <div class="footer">
    This is the footer
  </div>

</body>
</html>
