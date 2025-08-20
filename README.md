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
body {
  font-family: Arial, sans-serif;
  background: linear-gradient(to bottom, #f9f9f9, #d3e0ea);
  margin: 0;
  padding: 0;
  text-align: center;
}

header h1 {
  color: #333;
  margin: 20px 0;
}

.buttons-container button,
.back-btn,
#light-btn {
  display: block;
  margin: 15px auto;
  padding: 15px 30px;
  font-size: 18px;
  border: none;
  border-radius: 10px;
  background-color: #4CAF50;
  color: white;
  cursor: pointer;
}

.buttons-container button:hover,
.back-btn:hover,
#light-btn:hover {
  background-color: #45a049;
}

.page {
  display: none;
  padding: 20px;
}

.table {
  margin: 20px auto;
  text-align: center;
}

.row {
  display: flex;
  justify-content: space-around;
  margin: 10px 0;
}

function openPage(pageId) {
  document.getElementById(pageId).style.display = "block";
}

function closePage(pageId) {
  document.getElementById(pageId).style.display = "none";
}

// زر الإضاءة
document.getElementById("light-btn").addEventListener("click", function() {
  document.body.style.background = "white";
  alert("تم تفعيل الإضاءة");
});

// وظيفة إضافة صورة (سوف تفتح نافذة اختيار ملف)
function uploadImage(sectionId) {
  let input = document.createElement('input');
  input.type = 'file';
  input.accept = 'image/*';
  input.onchange = e => {
    let file = e.target.files[0];
    alert(`تم اختيار الصورة: ${file.name} لقسم ${sectionId}`);
  }
  input.click();
}
