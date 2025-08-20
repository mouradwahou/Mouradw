# Mouradw
موقع قسمي رائع ومسهلا يساعد التلاميذ
<!DOCTYPE html>
<html lang="ar">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>تطبيق القسم</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <header>
    <h1>مرحبا بكم في تطبيق قسمنا!</h1>
  </header>

  <main>
    <div class="buttons-container">
      <button onclick="openPage('frouds')">الفروض</button>
      <button onclick="openPage('exercises')">التمارين</button>
      <button onclick="openPage('students')">أسماء التلاميذ</button>
      <button onclick="openPage('timetable')">استعمال الزمن</button>
    </div>
  </main>

  <footer>
    <button id="light-btn">إضاءة</button>
  </footer>

  <!-- الصفحات الداخلية -->
  <div id="frouds" class="page">
    <h2>الفروض</h2>
    <div class="table">
      <p>موعد الفرض: ...</p>
      <p>مادة الفرض: ...</p>
    </div>
    <button class="back-btn" onclick="closePage('frouds')">عودة</button>
  </div>

  <div id="exercises" class="page">
    <h2>التمارين</h2>
    <div class="table">
      <div class="row">
        <p>اسم المادة</p>
        <p><button onclick="uploadImage('exercises')">أضف صورة</button></p>
      </div>
    </div>
    <button class="back-btn" onclick="closePage('exercises')">عودة</button>
  </div>

  <div id="students" class="page">
    <h2>أسماء التلاميذ</h2>
    <div class="table">
      <div class="row">
        <p>اسم التلميذ</p>
        <p>النسبة</p>
        <p>رقم التلميذ</p>
      </div>
    </div>
    <button class="back-btn" onclick="closePage('students')">عودة</button>
  </div>

  <div id="timetable" class="page">
    <h2>استعمال الزمن</h2>
    <p>يمكنك وضع صورة هنا</p>
    <button class="back-btn" onclick="closePage('timetable')">عودة</button>
  </div>

  <script src="script.js"></script>
</body>
</html>
