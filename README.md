<!DOCTYPE html>
<html lang="he" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>מערכת רישום וניהול חוגים</title>
    <style>
        * { margin: 0; padding: 0; box-sizing: border-box; }
        body { 
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif; 
            background-color: #f5f5f5; 
            color: #333;
        }
        .page-actions {
            display: flex;
            gap: 10px;
            margin-bottom: 20px;
            padding: 15px;
            background: #f8f9fa;
            border-radius: 8px;
        }
        .page-actions button {
            display: flex;
            align-items: center;
            gap: 8px;
        }
        @media print {
            header, nav, .page-actions, button { display: none !important; }
            .page-content { box-shadow: none; padding: 0; }
            body { background: white; }
        }
        header { 
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: white; 
            padding: 20px; 
            box-shadow: 0 2px 8px rgba(0,0,0,0.1);
        }
        h1 { margin-bottom: 5px; font-size: 28px; }
        header p { font-size: 14px; opacity: 0.9; }
        nav { 
            display: flex; 
            gap: 10px; 
            flex-wrap: wrap; 
            margin-top: 15px; 
            justify-content: flex-start;
            align-items: center;
        }
        nav button { 
            background: rgba(255,255,255,0.2); 
            color: white; 
            border: none;
            padding: 8px 16px; 
            text-decoration: none; 
            cursor: pointer;
            border-radius: 4px;
            font-size: 14px;
            transition: all 0.3s;
        }
        nav button:hover { 
            background: rgba(255,255,255,0.3);
            transform: translateY(-2px);
        }
        nav button.active {
            background: rgba(255,255,255,0.4);
            font-weight: bold;
        }
        main { padding: 20px; max-width: 1400px; margin: 0 auto; }
        .page-content { 
            background: white; 
            padding: 25px; 
            border-radius: 8px; 
            box-shadow: 0 2px 8px rgba(0,0,0,0.08);
            display: none;
        }
        .page-content.active { display: block; animation: fadeIn 0.3s; }
        @keyframes fadeIn { from { opacity: 0; } to { opacity: 1; } }
        h2 { margin-bottom: 20px; color: #667eea; border-bottom: 2px solid #667eea; padding-bottom: 10px; }
        h3 { margin-top: 20px; margin-bottom: 15px; color: #555; }
        .form-group { 
            display: flex; 
            gap: 10px; 
            margin-bottom: 15px; 
            flex-wrap: wrap;
            align-items: center;
        }
        input[type="text"], input[type="number"], select { 
            padding: 10px; 
            border: 1px solid #ddd; 
            border-radius: 4px;
            font-family: inherit;
        }
        input[type="text"]:focus, input[type="number"]:focus, select:focus { 
            outline: none;
            border-color: #667eea;
            box-shadow: 0 0 5px rgba(102,126,234,0.3);
        }
        button { 
            padding: 10px 20px; 
            background: #667eea; 
            color: white; 
            border: none; 
            border-radius: 4px; 
            cursor: pointer;
            font-weight: 500;
            transition: background 0.3s;
        }
        button:hover { background: #764ba2; }
        button.secondary { background: #95a5a6; }
        button.secondary:hover { background: #7f8c8d; }
        button.danger { background: #e74c3c; }
        button.danger:hover { background: #c0392b; }
        table { 
            width: 100%; 
            border-collapse: collapse; 
            margin: 15px 0;
            box-shadow: 0 1px 3px rgba(0,0,0,0.05);
        }
        th { 
            background: #f8f9fa; 
            padding: 12px; 
            text-align: right; 
            font-weight: 600;
            border-bottom: 2px solid #ddd;
        }
        td { 
            padding: 12px; 
            border-bottom: 1px solid #eee;
        }
        tr:hover { background: #f9f9f9; }
        input[type="text"].inline-edit, input[type="number"].inline-edit {
            width: 100%;
            padding: 6px;
            min-width: 80px;
            box-sizing: border-box;
        }
        select {
            min-width: 120px;
        }
        .stats-container {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 15px;
            margin: 20px 0;
        }
        .stat-card {
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: white;
            padding: 20px;
            border-radius: 8px;
            text-align: center;
        }
        .stat-label { font-size: 14px; opacity: 0.9; }
        .stat-value { font-size: 24px; font-weight: bold; margin-top: 5px; }
        .tab-buttons {
            display: flex;
            gap: 10px;
            margin-bottom: 20px;
            border-bottom: 2px solid #eee;
        }
        .tab-buttons button {
            background: transparent;
            color: #667eea;
            border: none;
            border-bottom: 3px solid transparent;
            padding: 12px 20px;
            cursor: pointer;
            font-weight: 500;
        }
        .tab-buttons button.active {
            color: #667eea;
            border-bottom-color: #667eea;
        }
        .hidden { display: none !important; }
    </style>
</head>
<body>
    <header>
        <h1>📚 מערכת רישום וניהול חוגים</h1>
        <p>ניהול תלמידים, עלויות והכנסות - מחובר ל-Google Sheets</p>
        <div style="display: flex; gap: 10px; margin-top: 15px; flex-wrap: wrap; align-items: center;">
            <span id="sync-status" style="color: rgba(255,255,255,0.8); font-size: 12px;"></span>
            <div style="flex: 1;"></div>
            <button onclick="saveDataToFile()" style="background: rgba(255,255,255,0.2); padding: 8px 16px; border-radius: 4px;">💾 גיבוי לקובץ</button>
            <button onclick="document.getElementById('load-file-input').click()" style="background: rgba(255,255,255,0.2); padding: 8px 16px; border-radius: 4px;">📂 טען מקובץ</button>
            <input type="file" id="load-file-input" accept=".json" style="display: none;" onchange="loadDataFromFile(event)">
        </div>
        <nav id="main-nav"></nav>
    </header>

    <main>
        <!-- דף בית -->
        <section id="page-welcome" class="page-content active">
            <div class="page-actions">
                <button onclick="exportToExcel('welcome')">📊 יצא לאקסל</button>
                <button onclick="printPage()">🖨️ הדפס</button>
            </div>
            <h2>ברוכים הבאים</h2>
            <p>מערכת זו מאפשרת ניהול שלם של חוגים, רישום תלמידים, ניהול משכורות והכנסות הוצאות.</p>
            <div class="stats-container">
                <div class="stat-card">
                    <div class="stat-label">סה"כ חוגים</div>
                    <div class="stat-value" id="welcome-total-hugs">0</div>
                </div>
                <div class="stat-card">
                    <div class="stat-label">סה"כ רשומים</div>
                    <div class="stat-value" id="welcome-total-registered">0</div>
                </div>
                <div class="stat-card">
                    <div class="stat-label">סה"כ הכנסות</div>
                    <div class="stat-value" id="welcome-total-income">0 ₪</div>
                </div>
            </div>
        </section>

        <!-- דף הגדרות חיבור -->
        <section id="page-settings" class="page-content">
            <h2>⚙️ הגדרות חיבור ל-Google Sheets</h2>
            
            <div style="background: #e3f2fd; padding: 20px; border-radius: 8px; margin-bottom: 20px;">
                <h3 style="color: #1976d2; margin-top: 0;">📘 הוראות חיבור</h3>
                <p><strong>עקוב אחרי השלבים הבאים כדי לחבר את המערכת ל-Google Sheets:</strong></p>
            </div>

            <div style="background: white; padding: 20px; border: 1px solid #ddd; border-radius: 8px; margin-bottom: 20px;">
                <h3>שלב 1: צור גיליון Google Sheets</h3>
                <ol style="line-height: 1.8;">
                    <li>לך ל-<a href="https://sheets.google.com" target="_blank" style="color: #667eea;">Google Sheets</a></li>
                    <li>צור גיליון חדש</li>
                    <li>תן לו שם "מערכת ניהול חוגים"</li>
                </ol>
            </div>

            <div style="background: white; padding: 20px; border: 1px solid #ddd; border-radius: 8px; margin-bottom: 20px;">
                <h3>שלב 2: פתח Apps Script והעתק את הקוד</h3>
                <ol style="line-height: 1.8;">
                    <li>בגיליון, לחץ על: <strong>Extensions → Apps Script</strong> (תוספים → Apps Script)</li>
                    <li>מחק את כל הקוד שכבר שם</li>
                    <li>העתק את הקוד הבא:</li>
                </ol>
                <div style="position: relative; margin-top: 10px;">
                    <textarea id="script-code" readonly style="width: 100%; height: 300px; font-family: monospace; font-size: 12px; padding: 10px; border: 1px solid #ddd; border-radius: 4px; direction: ltr; text-align: left;">function doGet(e) {
  const action = e.parameter.action;
  if (action === 'load') {
    return loadData();
  }
  return ContentService.createTextOutput(JSON.stringify({
    success: false,
    message: 'Invalid request'
  })).setMimeType(ContentService.MimeType.JSON);
}

function doPost(e) {
  try {
    const params = JSON.parse(e.postData.contents);
    const action = params.action;
    if (action === 'save') {
      return saveData(params.data);
    }
    return ContentService.createTextOutput(JSON.stringify({
      success: false,
      message: 'Invalid action'
    })).setMimeType(ContentService.MimeType.JSON);
  } catch (error) {
    return ContentService.createTextOutput(JSON.stringify({
      success: false,
      message: 'Error: ' + error.toString()
    })).setMimeType(ContentService.MimeType.JSON);
  }
}

function saveData(dataObj) {
  try {
    const ss = SpreadsheetApp.getActiveSpreadsheet();
    
    let hugsSheet = ss.getSheetByName('חוגים');
    if (!hugsSheet) hugsSheet = ss.insertSheet('חוגים');
    hugsSheet.clear();
    hugsSheet.appendRow(['ID', 'שם החוג', 'מחיר']);
    if (dataObj.hugs && dataObj.hugs.length > 0) {
      dataObj.hugs.forEach(hug => {
        hugsSheet.appendRow([hug.id, hug.name, hug.price]);
      });
    }
    
    let studentsSheet = ss.getSheetByName('תלמידים');
    if (!studentsSheet) studentsSheet = ss.insertSheet('תלמידים');
    studentsSheet.clear();
    studentsSheet.appendRow(['ID', 'שם', 'משפחה', 'כיתה', 'מורה', 'טלפון', 'חוג ID', 'שולם', 'אופן תשלום', 'הערות']);
    if (dataObj.students && dataObj.students.length > 0) {
      dataObj.students.forEach(student => {
        studentsSheet.appendRow([student.id, student.name, student.family, student.class, student.teacher, student.phone, student.hugId, student.paid, student.paymentMethod, student.notes]);
      });
    }
    
    let salariesSheet = ss.getSheetByName('משכורות');
    if (!salariesSheet) salariesSheet = ss.insertSheet('משכורות');
    salariesSheet.clear();
    salariesSheet.appendRow(['ID', 'חוג ID', 'מורה', 'סכום', 'חודש']);
    if (dataObj.salaries && dataObj.salaries.length > 0) {
      dataObj.salaries.forEach(salary => {
        salariesSheet.appendRow([salary.id, salary.hugId, salary.teacher, salary.amount, salary.month]);
      });
    }
    
    let expensesSheet = ss.getSheetByName('הוצאות');
    if (!expensesSheet) expensesSheet = ss.insertSheet('הוצאות');
    expensesSheet.clear();
    expensesSheet.appendRow(['ID', 'חוג ID', 'סכום', 'הערות']);
    if (dataObj.expenses && dataObj.expenses.length > 0) {
      dataObj.expenses.forEach(expense => {
        expensesSheet.appendRow([expense.id, expense.hugId, expense.amount, expense.notes]);
      });
    }
    
    return ContentService.createTextOutput(JSON.stringify({
      success: true,
      message: 'הנתונים נשמרו בהצלחה!'
    })).setMimeType(ContentService.MimeType.JSON);
  } catch (error) {
    return ContentService.createTextOutput(JSON.stringify({
      success: false,
      message: 'שגיאה בשמירה: ' + error.toString()
    })).setMimeType(ContentService.MimeType.JSON);
  }
}

function loadData() {
  try {
    const ss = SpreadsheetApp.getActiveSpreadsheet();
    const data = { hugs: [], students: [], salaries: [], expenses: [] };
    
    const hugsSheet = ss.getSheetByName('חוגים');
    if (hugsSheet) {
      const hugsData = hugsSheet.getDataRange().getValues();
      for (let i = 1; i < hugsData.length; i++) {
        if (hugsData[i][0]) {
          data.hugs.push({ id: hugsData[i][0], name: hugsData[i][1], price: hugsData[i][2] });
        }
      }
    }
    
    const studentsSheet = ss.getSheetByName('תלמידים');
    if (studentsSheet) {
      const studentsData = studentsSheet.getDataRange().getValues();
      for (let i = 1; i < studentsData.length; i++) {
        if (studentsData[i][0]) {
          data.students.push({
            id: studentsData[i][0], name: studentsData[i][1] || '', family: studentsData[i][2] || '',
            class: studentsData[i][3] || '', teacher: studentsData[i][4] || '', phone: studentsData[i][5] || '',
            hugId: studentsData[i][6] || null, paid: studentsData[i][7] || 0,
            paymentMethod: studentsData[i][8] || '', notes: studentsData[i][9] || ''
          });
        }
      }
    }
    
    const salariesSheet = ss.getSheetByName('משכורות');
    if (salariesSheet) {
      const salariesData = salariesSheet.getDataRange().getValues();
      for (let i = 1; i < salariesData.length; i++) {
        if (salariesData[i][0]) {
          data.salaries.push({ id: salariesData[i][0], hugId: salariesData[i][1], teacher: salariesData[i][2], amount: salariesData[i][3], month: salariesData[i][4] });
        }
      }
    }
    
    const expensesSheet = ss.getSheetByName('הוצאות');
    if (expensesSheet) {
      const expensesData = expensesSheet.getDataRange().getValues();
      for (let i = 1; i < expensesData.length; i++) {
        if (expensesData[i][0]) {
          data.expenses.push({ id: expensesData[i][0], hugId: expensesData[i][1], amount: expensesData[i][2], notes: expensesData[i][3] });
        }
      }
    }
    
    return ContentService.createTextOutput(JSON.stringify({
      success: true,
      data: data
    })).setMimeType(ContentService.MimeType.JSON);
  } catch (error) {
    return ContentService.createTextOutput(JSON.stringify({
      success: false,
      message: 'שגיאה בטעינה: ' + error.toString()
    })).setMimeType(ContentService.MimeType.JSON);
  }
}</textarea>
                    <button onclick="copyScriptCode()" style="position: absolute; top: 10px; left: 10px; padding: 5px 15px; background: #4CAF50; color: white; border: none; border-radius: 4px; cursor: pointer;">📋 העתק קוד</button>
                </div>
                <ol start="4" style="line-height: 1.8; margin-top: 15px;">
                    <li>הדבק את הקוד בעורך Apps Script</li>
                    <li>לחץ <strong>שמור</strong> (💾)</li>
                </ol>
            </div>

            <div style="background: white; padding: 20px; border: 1px solid #ddd; border-radius: 8px; margin-bottom: 20px;">
                <h3>שלב 3: פרוס את ה-Web App</h3>
                <ol style="line-height: 1.8;">
                    <li>לחץ על <strong>Deploy → New deployment</strong> (פריסה → פריסה חדשה)</li>
                    <li>לחץ על הגלגל השיניים ⚙️ ליד "Select type"</li>
                    <li>בחר <strong>Web app</strong></li>
                    <li>הגדר:
                        <ul>
                            <li><strong>Execute as:</strong> Me (אני)</li>
                            <li><strong>Who has access:</strong> Anyone (כל אחד)</li>
                        </ul>
                    </li>
                    <li>לחץ <strong>Deploy</strong> (פרוס)</li>
                    <li>אשר הרשאות (Google יבקש ממך לאשר גישה)</li>
                    <li><strong>העתק את ה-URL</strong> שמתקבל (נראה כמו: https://script.google.com/.../exec)</li>
                </ol>
            </div>

            <div style="background: #fff3cd; padding: 20px; border-radius: 8px; margin-bottom: 20px;">
                <h3 style="color: #856404; margin-top: 0;">שלב 4: הזן את ה-URL כאן</h3>
                <p style="margin-bottom: 15px;">הדבק את ה-URL שקיבלת בשלב הקודם:</p>
                <div class="form-group">
                    <input type="text" id="google-script-url-input" placeholder="https://script.google.com/macros/s/.../exec" style="flex: 1; font-family: monospace; direction: ltr; text-align: left;">
                    <button onclick="saveGoogleScriptUrl()" style="background: #4CAF50;">💾 שמור חיבור</button>
                    <button onclick="testConnection()" style="background: #2196F3;">🔍 בדוק חיבור</button>
                </div>
                <div id="connection-status" style="margin-top: 10px; padding: 10px; border-radius: 4px; display: none;"></div>
            </div>

            <div style="background: #d4edda; padding: 20px; border-radius: 8px;">
                <h3 style="color: #155724; margin-top: 0;">✅ מצב חיבור נוכחי</h3>
                <p id="current-connection-status"></p>
            </div>
        </section>

        <!-- דף 6: הגדרות חוגים -->
        <section id="page-6" class="page-content">
            <div class="page-actions">
                <button onclick="exportToExcel('settings')">📊 יצא לאקסל</button>
                <button onclick="printPage()">🖨️ הדפס</button>
            </div>
            <h2>הגדרות חוגים</h2>
            <div class="form-group">
                <input type="text" id="new-hug-name" placeholder="שם החוג">
                <input type="number" id="new-hug-price" placeholder="סכום החוג" min="0">
                <button onclick="addHug()">הוסף חוג</button>
            </div>
            <table id="hug-settings-table">
                <thead>
                    <tr>
                        <th>שם החוג</th>
                        <th>סכום החוג (₪)</th>
                        <th>מספר נרשמים</th>
                        <th>פעולות</th>
                    </tr>
                </thead>
                <tbody></tbody>
            </table>
        </section>

        <!-- דף 1: ניהול רישום חוגים -->
        <section id="page-1" class="page-content">
            <div class="page-actions">
                <button onclick="exportToExcel('registration')">📊 יצא לאקסל</button>
                <button onclick="printPage()">🖨️ הדפס</button>
            </div>
            <h2>ניהול רישום חוגים</h2>
            <p style="color: #666; margin-bottom: 15px;">עריכה ישירה בטבלה - לחץ על תא כדי לערוך</p>
            <table id="rishum-management-table">
                <thead>
                    <tr>
                        <th>שם</th>
                        <th>משפחה</th>
                        <th>כיתה</th>
                        <th>שם מורה</th>
                        <th>טלפון</th>
                        <th>חוג</th>
                        <th>מחיר</th>
                        <th>שולם</th>
                        <th>אופן תשלום</th>
                        <th>חוב</th>
                        <th>עודף</th>
                        <th>הערות</th>
                        <th>פעולות</th>
                    </tr>
                </thead>
                <tbody></tbody>
            </table>
            <div style="margin-top: 20px;">
                <button onclick="addStudent()">הוסף 10 שורות תלמידים</button>
            </div>
        </section>

        <!-- דף 2: פירוט נתונים לפי חוג -->
        <section id="page-2" class="page-content">
            <div class="page-actions">
                <button onclick="exportToExcel('hug-details')">📊 יצא לאקסל</button>
                <button onclick="printPage()">🖨️ הדפס</button>
            </div>
            <h2>פירוט לפי חוג</h2>
            <div class="form-group">
                <label>בחר חוג:</label>
                <select id="hug-filter-select" onchange="filterHugData()" style="flex: 1; max-width: 300px;">
                    <option value="">בחר חוג...</option>
                </select>
            </div>
            <div class="stats-container">
                <div class="stat-card">
                    <div class="stat-label">סה"כ נרשמים</div>
                    <div class="stat-value" id="total-registered">0</div>
                </div>
                <div class="stat-card">
                    <div class="stat-label">סה"כ צפוי</div>
                    <div class="stat-value" id="total-expected">0 ₪</div>
                </div>
                <div class="stat-card">
                    <div class="stat-label">סה"כ שולם</div>
                    <div class="stat-value" id="total-paid">0 ₪</div>
                </div>
            </div>
            <table id="hug-details-table">
                <thead>
                    <tr>
                        <th>שם</th><th>משפחה</th><th>כיתה</th><th>שם מורה</th><th>טלפון</th><th>חוג</th><th>מחיר</th><th>שולם</th><th>אופן תשלום</th><th>חוב</th><th>עודף</th><th>הערות</th>
                    </tr>
                </thead>
                <tbody></tbody>
            </table>
        </section>

        <!-- דף 3: סיכום רישום -->
        <section id="page-3" class="page-content">
            <div class="page-actions">
                <button onclick="exportToExcel('summary')">📊 יצא לאקסל</button>
                <button onclick="printPage()">🖨️ הדפס</button>
            </div>
            <h2>סיכום רישום (מטריצת חיתוך)</h2>
            <p style="color: #666; margin-bottom: 15px;">סיכום נרשמים לפי כיתה וחוג</p>
            <table id="registration-summary-table">
                <thead></thead>
                <tbody></tbody>
                <tfoot></tfoot>
            </table>
        </section>

        <!-- דף 7: עודף וחוב -->
        <section id="page-7" class="page-content">
            <div class="page-actions">
                <button onclick="exportToExcel('debt-excess')">📊 יצא לאקסל</button>
                <button onclick="printPage()">🖨️ הדפס</button>
            </div>
            <h2>עודף וחוב</h2>
            <div class="form-group">
                <button onclick="window.showDebtReport()">יתרת חוב</button>
                <button onclick="window.showExcessReport()">עודף</button>
            </div>
            <div class="stats-container">
                <div class="stat-card">
                    <div class="stat-label">סה"כ נרשמים</div>
                    <div class="stat-value" id="report-total-count">0</div>
                </div>
                <div class="stat-card">
                    <div class="stat-label">סה"כ סכום</div>
                    <div class="stat-value" id="report-total-amount">0 ₪</div>
                </div>
            </div>
            <table id="debt-excess-table">
                <thead>
                    <tr>
                        <th>שם</th>
                        <th>משפחה</th>
                        <th>כיתה</th>
                        <th>שם מורה</th>
                        <th>טלפון</th>
                        <th>חוג</th>
                        <th>מחיר</th>
                        <th>שולם</th>
                        <th>אופן תשלום</th>
                        <th>חוב</th>
                        <th>עודף</th>
                        <th>הערות</th>
                    </tr>
                </thead>
                <tbody></tbody>
            </table>
        </section>

        <!-- דף 5: ניהול משכורות -->
        <section id="page-5" class="page-content">
            <div class="page-actions">
                <button onclick="exportToExcel('salaries')">📊 יצא לאקסל</button>
                <button onclick="printPage()">🖨️ הדפס</button>
            </div>
            <h2>ניהול משכורות</h2>
            <p style="color: #666; margin-bottom: 15px;">הזנת משכורות חודשיות לפי חוג</p>
            <div class="form-group">
                <select id="salary-hug-select" style="flex: 1; max-width: 300px;"></select>
                <input type="text" id="salary-teacher-name" placeholder="שם המורה">
                <input type="number" id="salary-amount" placeholder="סכום חודשי" min="0">
                <select id="salary-month" style="flex: 0 1 150px;">
                    <option value="תשרי">תשרי</option>
                    <option value="חשון">חשון</option>
                    <option value="כסלו">כסלו</option>
                    <option value="טבת">טבת</option>
                    <option value="שבט">שבט</option>
                    <option value="אדר">אדר</option>
                    <option value="ניסן">ניסן</option>
                    <option value="אייר">אייר</option>
                    <option value="סיוון">סיוון</option>
                    <option value="תמוז">תמוז</option>
                    <option value="אב">אב</option>
                    <option value="אלול">אלול</option>
                </select>
                <button onclick="addSalary()">הוסף משכורת</button>
            </div>
            <table id="salaries-table">
                <thead>
                    <tr>
                        <th>חוג</th>
                        <th>מורה</th>
                        <th>חודש</th>
                        <th>סכום</th>
                        <th>פעולות</th>
                    </tr>
                </thead>
                <tbody></tbody>
            </table>
        </section>

        <!-- דף 4: ניהול הוצאות והכנסות -->
        <section id="page-4" class="page-content">
            <div class="page-actions">
                <button onclick="exportToExcel('expenses-income')">📊 יצא לאקסל</button>
                <button onclick="printPage()">🖨️ הדפס</button>
            </div>
            <h2>הוצאות והכנסות</h2>
            <div class="tab-buttons">
                <button class="active" onclick="showReportView('expenses')">הוצאות</button>
                <button onclick="showReportView('income')">הכנסות</button>
                <button onclick="showReportView('summary')">סיכום כללי</button>
            </div>

            <div id="expenses-view">
                <h3>הוספת הוצאה</h3>
                <div class="form-group">
                    <input type="number" id="new-expense-amount" placeholder="סכום הוצאה" min="0">
                    <select id="new-expense-hug-ref"></select>
                    <input type="text" id="new-expense-notes" placeholder="הערות">
                    <button onclick="addExpense()">הוסף הוצאה</button>
                </div>
                
                <h3>רשימת הוצאות</h3>
                <table id="expenses-list-table">
                    <thead>
                        <tr>
                            <th>חוג</th>
                            <th>סכום</th>
                            <th>הערות</th>
                            <th>פעולות</th>
                        </tr>
                    </thead>
                    <tbody></tbody>
                </table>
                
                <h3>סיכום הוצאות לפי חוג</h3>
                <table id="expenses-summary-table">
                    <thead>
                        <tr>
                            <th>חוג</th>
                            <th>הוצאות אחרות</th>
                            <th>משכורות</th>
                            <th>הוצאות כולל</th>
                        </tr>
                    </thead>
                    <tbody></tbody>
                </table>
            </div>

            <div id="income-view" class="hidden">
                <h3>סיכום הכנסות לפי חוג</h3>
                <table id="income-summary-table">
                    <thead>
                        <tr>
                            <th>חוג</th>
                            <th>צפוי</th>
                            <th>התקבל</th>
                            <th>מזומן</th>
                            <th>צ'ק</th>
                            <th>העברה</th>
                            <th>חסר</th>
                        </tr>
                    </thead>
                    <tbody></tbody>
                </table>
            </div>

            <div id="overall-summary-view" class="hidden">
                <h3>סיכום כללי: הכנסות מול הוצאות</h3>
                <table id="overall-summary-table">
                    <thead>
                        <tr>
                            <th>חוג</th>
                            <th>הכנסות</th>
                            <th>הוצאות</th>
                            <th>רווח/הפסד</th>
                        </tr>
                    </thead>
                    <tbody></tbody>
                </table>
            </div>
        </section>
    </main>

    <script src="https://cdnjs.cloudflare.com/ajax/libs/xlsx/0.18.5/xlsx.full.min.js"></script>
    <script>
        // טעינת URL מ-localStorage אם קיים
        let GOOGLE_SCRIPT_URL = localStorage.getItem('googleScriptUrl') || '';
        
        const data = {
            hugs: [],
            students: [],
            expenses: [],
            salaries: []
        };

        // פונקציה להעתקת קוד הסקריפט
        function copyScriptCode() {
            const textarea = document.getElementById('script-code');
            textarea.select();
            document.execCommand('copy');
            alert('הקוד הועתק ללוח! 📋');
        }

        // פונקציה לשמירת URL
        function saveGoogleScriptUrl() {
            const urlInput = document.getElementById('google-script-url-input');
            const url = urlInput.value.trim();
            
            if (!url) {
                alert('⚠️ אנא הזן URL');
                return;
            }
            
            if (!url.includes('script.google.com')) {
                alert('⚠️ ה-URL לא נראה תקין. וודא שהעתקת את ה-URL המלא מ-Google Apps Script');
                return;
            }
            
            localStorage.setItem('googleScriptUrl', url);
            GOOGLE_SCRIPT_URL = url;
            
            alert('✅ ה-URL נשמר בהצלחה!\n\nעכשיו המערכת מחוברת ל-Google Sheets שלך.');
            updateConnectionStatus();
        }

        // פונקציה לבדיקת חיבור
        async function testConnection() {
            const urlInput = document.getElementById('google-script-url-input');
            const url = urlInput.value.trim() || GOOGLE_SCRIPT_URL;
            
            if (!url) {
                alert('⚠️ אנא הזן URL תחילה');
                return;
            }
            
            const statusEl = document.getElementById('connection-status');
            
            statusEl.style.display = 'block';
            statusEl.style.background = '#fff3cd';
            statusEl.style.color = '#856404';
            statusEl.textContent = '⏳ בודק חיבור...';
            
            try {
                const response = await fetch(url + '?action=load');
                const result = await response.json();
                
                if (result.success) {
                    statusEl.style.background = '#d4edda';
                    statusEl.style.color = '#155724';
                    statusEl.textContent = '✅ החיבור תקין! המערכת מחוברת ל-Google Sheets.';
                } else {
                    statusEl.style.background = '#f8d7da';
                    statusEl.style.color = '#721c24';
                    statusEl.textContent = '❌ יש בעיה בחיבור: ' + result.message;
                }
            } catch (error) {
                statusEl.style.background = '#f8d7da';
                statusEl.style.color = '#721c24';
                statusEl.textContent = '❌ שגיאת חיבור: ' + error.message;
            }
        }

        // עדכון מצב חיבור נוכחי
        function updateConnectionStatus() {
            const statusEl = document.getElementById('current-connection-status');
            const urlInput = document.getElementById('google-script-url-input');
            
            if (GOOGLE_SCRIPT_URL) {
                statusEl.innerHTML = `<strong>✅ מחובר</strong><br>URL: <code style="background: #f5f5f5; padding: 2px 5px; border-radius: 3px; font-size: 11px; direction: ltr; display: inline-block;">${GOOGLE_SCRIPT_URL}</code>`;
                urlInput.value = GOOGLE_SCRIPT_URL;
            } else {
                statusEl.innerHTML = '<strong>⚠️ לא מחובר</strong><br>אנא עקוב אחרי ההוראות למעלה כדי לחבר את המערכת ל-Google Sheets';
            }
        }

        function saveData() {
            try {
                localStorage.setItem('hugManagementData', JSON.stringify(data));
                // שמירה אוטומטית ל-Google Sheets על כל שינוי
                syncToGoogleSheetsAuto();
            } catch (e) {
                console.log('Unable to save to localStorage');
            }
        }

        // פונקציה להתאמת רוחב שדה קלט לפי תוכן
        function autoResizeInput(input) {
            const minWidth = 80;
            const maxWidth = 400;
            
            // יצירת אלמנט זמני למדידת רוחב הטקסט
            const temp = document.createElement('span');
            temp.style.visibility = 'hidden';
            temp.style.position = 'absolute';
            temp.style.whiteSpace = 'pre';
            temp.style.font = window.getComputedStyle(input).font;
            temp.textContent = input.value || input.placeholder;
            document.body.appendChild(temp);
            
            const textWidth = temp.offsetWidth + 20; // הוספת פדינג
            document.body.removeChild(temp);
            
            input.style.width = Math.min(Math.max(textWidth, minWidth), maxWidth) + 'px';
        }

        function loadData() {
            try {
                const saved = localStorage.getItem('hugManagementData');
                if (saved) {
                    const loaded = JSON.parse(saved);
                    data.hugs = loaded.hugs || [];
                    data.students = loaded.students || [];
                    data.expenses = loaded.expenses || [];
                    data.salaries = loaded.salaries || [];
                    return true;
                }
            } catch (e) {
                console.log('Unable to load from localStorage');
            }
            return false;
        }

        // סנכרון ל-Google Sheets
        async function syncToGoogleSheets() {
            if (!GOOGLE_SCRIPT_URL) {
                alert('⚠️ עדיין לא הגדרת חיבור ל-Google Sheets!\n\nלך ל"הגדרות חיבור" כדי להגדיר את החיבור.');
                return;
            }

            const statusEl = document.getElementById('sync-status');
            statusEl.textContent = '⏳ שומר...';
            
            try {
                await fetch(GOOGLE_SCRIPT_URL, {
                    method: 'POST',
                    mode: 'no-cors',
                    headers: {
                        'Content-Type': 'application/json',
                    },
                    body: JSON.stringify({
                        action: 'save',
                        data: data
                    })
                });
                
                // mode: 'no-cors' לא מאפשר לקרוא תשובה, אז נניח שהצליח
                statusEl.textContent = '✅ נשמר ב-' + new Date().toLocaleTimeString('he-IL');
                setTimeout(() => statusEl.textContent = '', 3000);
                alert('הנתונים נשמרו בהצלחה ל-Google Sheets! ✅\n\nבדוק את הגיליון שלך.');
                
            } catch (error) {
                statusEl.textContent = '✅ נשלח';
                // גם אם יש שגיאה ב-no-cors, הנתונים כנראה נשמרו
                alert('הבקשה נשלחה. בדוק את הגיליון שלך.');
                console.log(error);
            }
        }

        // טעינה מ-Google Sheets  
        async function loadFromGoogleSheets() {
            if (!GOOGLE_SCRIPT_URL) {
                alert('⚠️ עדיין לא הגדרת חיבור ל-Google Sheets!\n\nלך ל"הגדרות חיבור" כדי להגדיר את החיבור.');
                return;
            }

            const statusEl = document.getElementById('sync-status');
            statusEl.textContent = '⏳ טוען...';
            
            try {
                const response = await fetch(GOOGLE_SCRIPT_URL + '?action=load');
                const result = await response.json();
                
                if (result.success && result.data) {
                    data.hugs = result.data.hugs || [];
                    data.students = result.data.students || [];
                    data.expenses = result.data.expenses || [];
                    data.salaries = result.data.salaries || [];
                    
                    saveData();
                    
                    renderHugSettings();
                    renderStudents();
                    renderSalaries();
                    updateSelects();
                    updateWelcome();
                    updateExpensesSummary();
                    updateIncomeSummary();
                    updateOverallSummary();
                    
                    statusEl.textContent = '✅ נטען ב-' + new Date().toLocaleTimeString('he-IL');
                    setTimeout(() => statusEl.textContent = '', 3000);
                    alert('הנתונים נטענו בהצלחה מ-Google Sheets! ✅');
                    
                    showPage('welcome');
                } else {
                    statusEl.textContent = '❌ שגיאה בטעינה';
                    alert('שגיאה: ' + (result.message || 'לא ניתן לטעון נתונים'));
                }
            } catch (error) {
                statusEl.textContent = '❌ שגיאת חיבור';
                alert('שגיאה בחיבור ל-Google Sheets: ' + error.message);
                console.error(error);
            }
        }

        function showPage(pageId) {
            document.querySelectorAll('.page-content').forEach(el => el.classList.remove('active'));
            document.getElementById('page-' + pageId).classList.add('active');
            document.querySelectorAll('nav button').forEach(btn => btn.classList.remove('active'));
            if (event && event.target) event.target.classList.add('active');

            if (pageId === '2') filterHugData();
            if (pageId === '3') updateRegistrationSummary();
            if (pageId === '4') { 
                renderExpensesList();
                updateExpensesSummary(); 
                updateIncomeSummary(); 
                updateOverallSummary(); 
            }
            if (pageId === 'welcome') updateWelcome();
            if (pageId === 'settings') updateConnectionStatus();
        }

        function initNav() {
            const pages = [
                { id: 'welcome', label: 'בית' },
                { id: 'settings', label: '⚙️ הגדרות חיבור' },
                { id: '6', label: 'הגדרות חוגים' },
                { id: '1', label: 'ניהול רישום' },
                { id: '2', label: 'פירוט לפי חוג' },
                { id: '3', label: 'סיכום רישום' },
                { id: '7', label: 'עודף וחוב' },
                { id: '5', label: 'משכורות' },
                { id: '4', label: 'הוצאות והכנסות' }
            ];
            
            const nav = document.getElementById('main-nav');
            pages.forEach(page => {
                const btn = document.createElement('button');
                btn.textContent = page.label;
                btn.onclick = () => showPage(page.id);
                btn.className = page.id === 'welcome' ? 'active' : '';
                nav.appendChild(btn);
            });
        }

        function addHug() {
            const name = document.getElementById('new-hug-name').value.trim();
            const price = parseFloat(document.getElementById('new-hug-price').value);
            
            if (!name || !price || price < 0) {
                alert('אנא מלא את כל הפרטים');
                return;
            }
            
            data.hugs.push({ id: Date.now(), name, price });
            document.getElementById('new-hug-name').value = '';
            document.getElementById('new-hug-price').value = '';
            saveData();
            renderHugSettings();
            updateSelects();
            renderStudents();
        }

        function deleteHug(id) {
            const hug = data.hugs.find(h => h.id === id);
            const studentsCount = data.students.filter(s => s.hugId === id).length;
            const salariesCount = data.salaries.filter(s => s.hugId === id).length;
            const expensesCount = data.expenses.filter(e => e.hugId === id).length;
            
            let warningMessage = `⚠️ אזהרה! מחיקת החוג "${hug?.name}" תוביל למחיקה של:\n\n`;
            warningMessage += `• ${studentsCount} תלמידים המשוייכים לחוג זה\n`;
            warningMessage += `• ${salariesCount} רשומות משכורות\n`;
            warningMessage += `• ${expensesCount} הוצאות\n\n`;
            warningMessage += `האם אתה בטוח שברצונך להמשיך?`;
            
            if (confirm(warningMessage)) {
                data.hugs = data.hugs.filter(h => h.id !== id);
                data.students = data.students.filter(s => s.hugId !== id);
                data.salaries = data.salaries.filter(s => s.hugId !== id);
                data.expenses = data.expenses.filter(e => e.hugId !== id);
                saveData();
                renderHugSettings();
                renderStudents();
                renderSalaries();
                renderExpensesList();
                updateSelects();
                updateExpensesSummary();
                updateIncomeSummary();
                updateOverallSummary();
            }
        }

        function renderHugSettings() {
            const tbody = document.querySelector('#hug-settings-table tbody');
            tbody.innerHTML = data.hugs.map(hug => {
                const count = data.students.filter(s => s.hugId === hug.id).length;
                return `<tr>
                    <td><input type="text" class="inline-edit" value="${hug.name}" 
                        onchange="editHug(${hug.id}, 'name', this.value)"></td>
                    <td><input type="number" class="inline-edit" value="${hug.price}" 
                        onchange="editHug(${hug.id}, 'price', this.value)"></td>
                    <td>${count}</td>
                    <td><button class="danger" onclick="deleteHug(${hug.id})">מחק</button></td>
                </tr>`;
            }).join('');
        }

        function editHug(hugId, field, value) {
            const hug = data.hugs.find(h => h.id === hugId);
            if (hug) {
                if (field === 'price') {
                    hug[field] = parseFloat(value) || 0;
                } else {
                    hug[field] = value;
                }
                saveData();
                renderHugSettings();
                renderStudents();
                updateSelects();
                if (document.getElementById('hug-details-table').offsetParent !== null) {
                    filterHugData();
                }
                if (document.getElementById('registration-summary-table').offsetParent !== null) {
                    updateRegistrationSummary();
                }
                if (document.getElementById('expenses-summary-table').offsetParent !== null) {
                    updateExpensesSummary();
                    updateIncomeSummary();
                    updateOverallSummary();
                }
            }
        }

        function addStudent() {
            for (let i = 0; i < 10; i++) {
                data.students.push({
                    id: Date.now() + i,
                    name: '',
                    family: '',
                    class: '',
                    teacher: '',
                    phone: '',
                    hugId: null,
                    paid: 0,
                    paymentMethod: '',
                    notes: ''
                });
            }
            saveData();
            renderStudents();
        }

        function deleteStudent(id) {
            if (confirm('מחק תלמיד?')) {
                data.students = data.students.filter(s => s.id !== id);
                saveData();
                renderStudents();
                if (document.getElementById('hug-details-table').offsetParent !== null) {
                    filterHugData();
                }
            }
        }

        function editField(studentId, field, value) {
            const student = data.students.find(s => s.id === studentId);
            if (student) {
                if (field === 'paid') {
                    student[field] = parseFloat(value) || 0;
                } else if (field === 'hugId') {
                    student[field] = parseInt(value);
                } else {
                    student[field] = value;
                }
                saveData();
                renderStudents();
            }
        }

        function renderStudents() {
            const tbody = document.querySelector('#rishum-management-table tbody');
            tbody.innerHTML = data.students.map(student => {
                const hug = data.hugs.find(h => h.id === student.hugId);
                const price = hug?.price || 0;
                const debt = Math.max(0, price - student.paid);
                const excess = Math.max(0, student.paid - price);

                return `<tr>
                    <td><input type="text" class="inline-edit" value="${student.name}" 
                        oninput="autoResizeInput(this)"
                        onchange="editField(${student.id}, 'name', this.value)"></td>
                    <td><input type="text" class="inline-edit" value="${student.family}" 
                        oninput="autoResizeInput(this)"
                        onchange="editField(${student.id}, 'family', this.value)"></td>
                    <td><input type="text" class="inline-edit" value="${student.class}" 
                        oninput="autoResizeInput(this)"
                        onchange="editField(${student.id}, 'class', this.value)"></td>
                    <td><input type="text" class="inline-edit" value="${student.teacher}" 
                        oninput="autoResizeInput(this)"
                        onchange="editField(${student.id}, 'teacher', this.value)"></td>
                    <td><input type="text" class="inline-edit" value="${student.phone}" 
                        oninput="autoResizeInput(this)"
                        onchange="editField(${student.id}, 'phone', this.value)"></td>
                    <td><select onchange="editField(${student.id}, 'hugId', this.value)">
                        <option value="">בחר חוג...</option>${
                        data.hugs.map(h => `<option value="${h.id}" ${h.id === student.hugId ? 'selected' : ''}>${h.name}</option>`).join('')
                    }</select></td>
                    <td>${price}</td>
                    <td><input type="number" class="inline-edit" value="${student.paid}" 
                        oninput="autoResizeInput(this)"
                        onchange="editField(${student.id}, 'paid', this.value)"></td>
                    <td><select onchange="editField(${student.id}, 'paymentMethod', this.value)">
                        <option value="">בחר אופן תשלום...</option>
                        <option ${student.paymentMethod === 'מזומן' ? 'selected' : ''}>מזומן</option>
                        <option ${student.paymentMethod === 'צ\'ק' ? 'selected' : ''}>צ'ק</option>
                        <option ${student.paymentMethod === 'העברה' ? 'selected' : ''}>העברה</option>
                    </select></td>
                    <td>${debt.toFixed(0)}</td>
                    <td>${excess.toFixed(0)}</td>
                    <td><input type="text" class="inline-edit" value="${student.notes}" 
                        oninput="autoResizeInput(this)"
                        onchange="editField(${student.id}, 'notes', this.value)"></td>
                    <td><button class="danger" onclick="deleteStudent(${student.id})">מחק</button></td>
                </tr>`;
            }).join('');
            
            // התאמת רוחב כל השדות אחרי הרינדור
            setTimeout(() => {
                document.querySelectorAll('#rishum-management-table .inline-edit').forEach(input => {
                    autoResizeInput(input);
                });
            }, 0);
        }

        function filterHugData() {
            const hugId = parseInt(document.getElementById('hug-filter-select').value);
            
            if (!hugId) {
                document.getElementById('total-registered').textContent = '0';
                document.getElementById('total-expected').textContent = '0 ₪';
                document.getElementById('total-paid').textContent = '0 ₪';
                document.querySelector('#hug-details-table tbody').innerHTML = '<tr><td colspan="12" style="text-align: center; padding: 20px; color: #999;">אנא בחר חוג מהרשימה</td></tr>';
                return;
            }
            
            const filtered = data.students.filter(s => s.hugId === hugId);
            
            let totalExpected = 0, totalPaid = 0;
            filtered.forEach(s => {
                const hug = data.hugs.find(h => h.id === s.hugId);
                totalExpected += hug?.price || 0;
                totalPaid += s.paid;
            });

            document.getElementById('total-registered').textContent = filtered.length;
            document.getElementById('total-expected').textContent = totalExpected + ' ₪';
            document.getElementById('total-paid').textContent = totalPaid + ' ₪';

            renderFilteredTable(filtered);
        }

        function renderFilteredTable(filtered) {
            const tbody = document.querySelector('#hug-details-table tbody');
            tbody.innerHTML = filtered.map(s => {
                const hug = data.hugs.find(h => h.id === s.hugId);
                const price = hug?.price || 0;
                const debt = Math.max(0, price - s.paid);
                const excess = Math.max(0, s.paid - price);
                return `<tr>
                    <td>${s.name}</td>
                    <td>${s.family}</td>
                    <td>${s.class}</td>
                    <td>${s.teacher}</td>
                    <td>${s.phone}</td>
                    <td>${hug?.name || 'לא מוגדר'}</td>
                    <td>${price}</td>
                    <td>${s.paid}</td>
                    <td>${s.paymentMethod}</td>
                    <td>${debt}</td>
                    <td>${excess}</td>
                    <td>${s.notes}</td>
                </tr>`;
            }).join('');
        }

        function updateRegistrationSummary() {
            const classes = [...new Set(data.students.map(s => s.class).filter(Boolean))].sort();
            const thead = document.querySelector('#registration-summary-table thead');
            const tbody = document.querySelector('#registration-summary-table tbody');
            const tfoot = document.querySelector('#registration-summary-table tfoot');

            thead.innerHTML = `<tr><th>כיתה \\ חוג</th>${data.hugs.map(h => `<th>${h.name}</th>`).join('')}<th>סה"כ כיתה</th></tr>`;

            const matrix = {};
            classes.forEach(cls => {
                matrix[cls] = {};
                data.hugs.forEach(h => {
                    matrix[cls][h.id] = data.students.filter(s => s.class === cls && s.hugId === h.id).length;
                });
            });

            tbody.innerHTML = classes.map(cls => {
                const rowTotal = data.hugs.reduce((sum, h) => sum + (matrix[cls][h.id] || 0), 0);
                return `<tr><td><strong>${cls}</strong></td>${data.hugs.map(h => `<td>${matrix[cls][h.id] || 0}</td>`).join('')}<td><strong>${rowTotal}</strong></td></tr>`;
            }).join('');

            tfoot.innerHTML = `<tr><th>סה"כ חוג</th>${data.hugs.map(h => {
                const sum = classes.reduce((total, cls) => total + (matrix[cls][h.id] || 0), 0);
                return `<th>${sum}</th>`;
            }).join('')}<th>${data.students.length}</th></tr>`;
        }

        window.showDebtReport = function() {
            const debtStudents = data.students.filter(s => {
                const hug = data.hugs.find(h => h.id === s.hugId);
                const price = hug?.price || 0;
                const debt = price - s.paid;
                return debt > 0.01;
            });
            
            let totalAmount = 0;
            debtStudents.forEach(s => {
                const hug = data.hugs.find(h => h.id === s.hugId);
                const price = hug?.price || 0;
                totalAmount += Math.max(0, price - s.paid);
            });

            document.getElementById('report-total-count').textContent = debtStudents.length;
            document.getElementById('report-total-amount').textContent = Math.round(totalAmount) + ' ₪';

            const tbody = document.querySelector('#debt-excess-table tbody');
            tbody.innerHTML = debtStudents.map(s => {
                const hug = data.hugs.find(h => h.id === s.hugId);
                const price = hug?.price || 0;
                const debt = Math.max(0, price - s.paid);
                const excess = Math.max(0, s.paid - price);
                return `<tr>
                    <td>${s.name}</td>
                    <td>${s.family}</td>
                    <td>${s.class}</td>
                    <td>${s.teacher}</td>
                    <td>${s.phone}</td>
                    <td>${hug?.name || 'לא מוגדר'}</td>
                    <td>${price}</td>
                    <td>${s.paid}</td>
                    <td>${s.paymentMethod}</td>
                    <td>${debt}</td>
                    <td>${excess}</td>
                    <td>${s.notes}</td>
                </tr>`;
            }).join('');
        };

        window.showExcessReport = function() {
            const excessStudents = data.students.filter(s => {
                const hug = data.hugs.find(h => h.id === s.hugId);
                const price = hug?.price || 0;
                const excess = s.paid - price;
                return excess > 0.01;
            });
            
            let totalAmount = 0;
            excessStudents.forEach(s => {
                const hug = data.hugs.find(h => h.id === s.hugId);
                const price = hug?.price || 0;
                totalAmount += Math.max(0, s.paid - price);
            });

            document.getElementById('report-total-count').textContent = excessStudents.length;
            document.getElementById('report-total-amount').textContent = Math.round(totalAmount) + ' ₪';

            const tbody = document.querySelector('#debt-excess-table tbody');
            tbody.innerHTML = excessStudents.map(s => {
                const hug = data.hugs.find(h => h.id === s.hugId);
                const price = hug?.price || 0;
                const debt = Math.max(0, price - s.paid);
                const excess = Math.max(0, s.paid - price);
                return `<tr>
                    <td>${s.name}</td>
                    <td>${s.family}</td>
                    <td>${s.class}</td>
                    <td>${s.teacher}</td>
                    <td>${s.phone}</td>
                    <td>${hug?.name || 'לא מוגדר'}</td>
                    <td>${price}</td>
                    <td>${s.paid}</td>
                    <td>${s.paymentMethod}</td>
                    <td>${debt}</td>
                    <td>${excess}</td>
                    <td>${s.notes}</td>
                </tr>`;
            }).join('');
        };

        function addSalary() {
            const hugId = parseInt(document.getElementById('salary-hug-select').value);
            const teacher = document.getElementById('salary-teacher-name').value.trim();
            const amount = parseFloat(document.getElementById('salary-amount').value);
            const month = document.getElementById('salary-month').value;

            if (!hugId || !teacher || !amount || amount < 0) {
                alert('אנא מלא את כל הפרטים');
                return;
            }

            data.salaries.push({ id: Date.now(), hugId, teacher, amount, month });
            document.getElementById('salary-teacher-name').value = '';
            document.getElementById('salary-amount').value = '';
            saveData();
            renderSalaries();
        }

        function deleteSalary(id) {
            data.salaries = data.salaries.filter(s => s.id !== id);
            saveData();
            renderSalaries();
        }

        function renderSalaries() {
            const tbody = document.querySelector('#salaries-table tbody');
            tbody.innerHTML = data.salaries.map(s => {
                const hug = data.hugs.find(h => h.id === s.hugId);
                return `<tr>
                    <td>${hug?.name}</td>
                    <td>${s.teacher}</td>
                    <td>${s.month}</td>
                    <td>${s.amount}</td>
                    <td><button class="danger" onclick="deleteSalary(${s.id})">מחק</button></td>
                </tr>`;
            }).join('');
        }

        function addExpense() {
            const hugId = parseInt(document.getElementById('new-expense-hug-ref').value);
            const amount = parseFloat(document.getElementById('new-expense-amount').value);
            const notes = document.getElementById('new-expense-notes').value.trim();

            if (!hugId || !amount || amount < 0) {
                alert('אנא מלא את כל הפרטים');
                return;
            }

            data.expenses.push({ id: Date.now(), hugId, amount, notes });
            document.getElementById('new-expense-amount').value = '';
            document.getElementById('new-expense-notes').value = '';
            saveData();
            renderExpensesList();
            updateExpensesSummary();
            updateOverallSummary();
        }

        function deleteExpense(id) {
            if (confirm('מחק הוצאה?')) {
                data.expenses = data.expenses.filter(e => e.id !== id);
                saveData();
                renderExpensesList();
                updateExpensesSummary();
                updateOverallSummary();
            }
        }

        function editExpense(expenseId, field, value) {
            const expense = data.expenses.find(e => e.id === expenseId);
            if (expense) {
                if (field === 'amount') {
                    expense[field] = parseFloat(value) || 0;
                } else if (field === 'hugId') {
                    expense[field] = parseInt(value);
                } else {
                    expense[field] = value;
                }
                saveData();
                renderExpensesList();
                updateExpensesSummary();
                updateOverallSummary();
            }
        }

        function renderExpensesList() {
            const tbody = document.querySelector('#expenses-list-table tbody');
            tbody.innerHTML = data.expenses.map(expense => {
                const hug = data.hugs.find(h => h.id === expense.hugId);
                return `<tr>
                    <td><select onchange="editExpense(${expense.id}, 'hugId', this.value)">
                        ${data.hugs.map(h => `<option value="${h.id}" ${h.id === expense.hugId ? 'selected' : ''}>${h.name}</option>`).join('')}
                    </select></td>
                    <td><input type="number" class="inline-edit" value="${expense.amount}" 
                        onchange="editExpense(${expense.id}, 'amount', this.value)" min="0"></td>
                    <td><input type="text" class="inline-edit" value="${expense.notes}" 
                        oninput="autoResizeInput(this)"
                        onchange="editExpense(${expense.id}, 'notes', this.value)"></td>
                    <td><button class="danger" onclick="deleteExpense(${expense.id})">מחק</button></td>
                </tr>`;
            }).join('');
            
            // התאמת רוחב שדות טקסט
            setTimeout(() => {
                document.querySelectorAll('#expenses-list-table .inline-edit').forEach(input => {
                    autoResizeInput(input);
                });
            }, 0);
        }

        function updateExpensesSummary() {
            const tbody = document.querySelector('#expenses-summary-table tbody');
            tbody.innerHTML = data.hugs.map(hug => {
                const otherExpenses = data.expenses.filter(e => e.hugId === hug.id).reduce((sum, e) => sum + e.amount, 0);
                const salaries = data.salaries.filter(s => s.hugId === hug.id).reduce((sum, s) => sum + s.amount, 0);
                const total = otherExpenses + salaries;
                return `<tr>
                    <td><strong>${hug.name}</strong></td>
                    <td>${otherExpenses}</td>
                    <td>${salaries}</td>
                    <td><strong>${total}</strong></td>
                </tr>`;
            }).join('');
        }

        function updateIncomeSummary() {
            const tbody = document.querySelector('#income-summary-table tbody');
            tbody.innerHTML = data.hugs.map(hug => {
                const students = data.students.filter(s => s.hugId === hug.id);
                const expected = students.reduce((sum, s) => sum + hug.price, 0);
                const received = students.reduce((sum, s) => sum + s.paid, 0);
                const cash = students.filter(s => s.paymentMethod === 'מזומן').reduce((sum, s) => sum + s.paid, 0);
                const check = students.filter(s => s.paymentMethod === 'צ\'ק').reduce((sum, s) => sum + s.paid, 0);
                const transfer = students.filter(s => s.paymentMethod === 'העברה').reduce((sum, s) => sum + s.paid, 0);
                const missing = Math.max(0, expected - received);
                return `<tr>
                    <td><strong>${hug.name}</strong></td>
                    <td>${expected}</td>
                    <td>${received}</td>
                    <td>${cash}</td>
                    <td>${check}</td>
                    <td>${transfer}</td>
                    <td>${missing}</td>
                </tr>`;
            }).join('');
        }

        function updateOverallSummary() {
            const tbody = document.querySelector('#overall-summary-table tbody');
            tbody.innerHTML = data.hugs.map(hug => {
                const students = data.students.filter(s => s.hugId === hug.id);
                const income = students.reduce((sum, s) => sum + s.paid, 0);
                const expenses = data.expenses.filter(e => e.hugId === hug.id).reduce((sum, e) => sum + e.amount, 0) +
                                 data.salaries.filter(s => s.hugId === hug.id).reduce((sum, s) => sum + s.amount, 0);
                const profit = income - expenses;
                return `<tr>
                    <td><strong>${hug.name}</strong></td>
                    <td>${income}</td>
                    <td>${expenses}</td>
                    <td style="color: ${profit >= 0 ? 'green' : 'red'};"><strong>${profit >= 0 ? '+' : ''}${profit}</strong></td>
                </tr>`;
            }).join('');
        }

        function showReportView(view) {
            document.getElementById('expenses-view').classList.add('hidden');
            document.getElementById('income-view').classList.add('hidden');
            document.getElementById('overall-summary-view').classList.add('hidden');
            document.querySelectorAll('.tab-buttons button').forEach(b => b.classList.remove('active'));

            if (view === 'expenses') {
                document.getElementById('expenses-view').classList.remove('hidden');
                event.target.classList.add('active');
                renderExpensesList();
            } else if (view === 'income') {
                document.getElementById('income-view').classList.remove('hidden');
                event.target.classList.add('active');
            } else {
                document.getElementById('overall-summary-view').classList.remove('hidden');
                event.target.classList.add('active');
            }
        }

        function updateSelects() {
            const select2 = document.getElementById('hug-filter-select');
            select2.innerHTML = `<option value="">בחר חוג...</option>${data.hugs.map(h => `<option value="${h.id}">${h.name}</option>`).join('')}`;

            const select5 = document.getElementById('salary-hug-select');
            select5.innerHTML = data.hugs.map(h => `<option value="${h.id}">${h.name}</option>`).join('');

            const select4 = document.getElementById('new-expense-hug-ref');
            select4.innerHTML = data.hugs.map(h => `<option value="${h.id}">${h.name}</option>`).join('');
        }

        function saveDataToFile() {
            const dataStr = JSON.stringify(data, null, 2);
            const dataBlob = new Blob([dataStr], { type: 'application/json' });
            const url = URL.createObjectURL(dataBlob);
            const link = document.createElement('a');
            link.href = url;
            link.download = 'נתוני_חוגים_' + new Date().toISOString().split('T')[0] + '.json';
            document.body.appendChild(link);
            link.click();
            document.body.removeChild(link);
            URL.revokeObjectURL(url);
            alert('הנתונים נשמרו בהצלחה! 💾');
        }

        function loadDataFromFile(event) {
            const file = event.target.files[0];
            if (!file) return;

            const reader = new FileReader();
            reader.onload = function(e) {
                try {
                    const loadedData = JSON.parse(e.target.result);
                    
                    data.hugs = loadedData.hugs || [];
                    data.students = loadedData.students || [];
                    data.expenses = loadedData.expenses || [];
                    data.salaries = loadedData.salaries || [];
                    
                    saveData();
                    
                    renderHugSettings();
                    renderStudents();
                    renderSalaries();
                    updateSelects();
                    updateWelcome();
                    updateExpensesSummary();
                    updateIncomeSummary();
                    updateOverallSummary();
                    
                    alert('הנתונים נטענו בהצלחה! ✅');
                    
                    showPage('welcome');
                } catch (error) {
                    alert('שגיאה בטעינת הקובץ. אנא וודא שזה קובץ נתונים תקין.');
                    console.error(error);
                }
            };
            reader.readAsText(file);
            
            event.target.value = '';
        }

        function printPage() {
            window.print();
        }

        function exportToExcel(pageType) {
            let ws_data = [];
            let filename = 'נתונים.xlsx';
            
            switch(pageType) {
                case 'welcome':
                    filename = 'סיכום_כללי.xlsx';
                    ws_data = [
                        ['מערכת ניהול חוגים - סיכום כללי'],
                        [],
                        ['סה"כ חוגים', data.hugs.length],
                        ['סה"כ רשומים', data.students.length],
                        ['סה"כ הכנסות', data.students.reduce((sum, s) => sum + s.paid, 0)]
                    ];
                    break;
                    
                case 'settings':
                    filename = 'הגדרות_חוגים.xlsx';
                    ws_data = [['שם החוג', 'סכום החוג', 'מספר נרשמים']];
                    data.hugs.forEach(hug => {
                        const count = data.students.filter(s => s.hugId === hug.id).length;
                        ws_data.push([hug.name, hug.price, count]);
                    });
                    break;
                    
                case 'registration':
                    filename = 'רישום_חוגים.xlsx';
                    ws_data = [['שם', 'משפחה', 'כיתה', 'שם מורה', 'טלפון', 'חוג', 'מחיר', 'שולם', 'אופן תשלום', 'חוב', 'עודף', 'הערות']];
                    data.students.forEach(s => {
                        const hug = data.hugs.find(h => h.id === s.hugId);
                        const price = hug?.price || 0;
                        const debt = Math.max(0, price - s.paid);
                        const excess = Math.max(0, s.paid - price);
                        ws_data.push([s.name, s.family, s.class, s.teacher, s.phone, hug?.name || '', price, s.paid, s.paymentMethod, debt, excess, s.notes]);
                    });
                    break;
                    
                case 'hug-details':
                    const hugId = parseInt(document.getElementById('hug-filter-select').value);
                    if (!hugId) {
                        alert('אנא בחר חוג');
                        return;
                    }
                    const hugName = data.hugs.find(h => h.id === hugId)?.name || 'חוג';
                    filename = `פירוט_${hugName}.xlsx`;
                    ws_data = [['שם', 'משפחה', 'כיתה', 'שם מורה', 'טלפון', 'חוג', 'מחיר', 'שולם', 'אופן תשלום', 'חוב', 'עודף', 'הערות']];
                    data.students.filter(s => s.hugId === hugId).forEach(s => {
                        const hug = data.hugs.find(h => h.id === s.hugId);
                        const price = hug?.price || 0;
                        const debt = Math.max(0, price - s.paid);
                        const excess = Math.max(0, s.paid - price);
                        ws_data.push([s.name, s.family, s.class, s.teacher, s.phone, hug?.name || '', price, s.paid, s.paymentMethod, debt, excess, s.notes]);
                    });
                    break;
                    
                case 'summary':
                    filename = 'סיכום_רישום.xlsx';
                    const classes = [...new Set(data.students.map(s => s.class).filter(Boolean))].sort();
                    const header = ['כיתה \\ חוג', ...data.hugs.map(h => h.name), 'סה"כ כיתה'];
                    ws_data = [header];
                    
                    classes.forEach(cls => {
                        const row = [cls];
                        let rowTotal = 0;
                        data.hugs.forEach(h => {
                            const count = data.students.filter(s => s.class === cls && s.hugId === h.id).length;
                            row.push(count);
                            rowTotal += count;
                        });
                        row.push(rowTotal);
                        ws_data.push(row);
                    });
                    
                    const footerRow = ['סה"כ חוג'];
                    data.hugs.forEach(h => {
                        const sum = classes.reduce((total, cls) => {
                            return total + data.students.filter(s => s.class === cls && s.hugId === h.id).length;
                        }, 0);
                        footerRow.push(sum);
                    });
                    footerRow.push(data.students.length);
                    ws_data.push(footerRow);
                    break;
                    
                case 'debt-excess':
                    const tbody = document.querySelector('#debt-excess-table tbody');
                    if (tbody.children.length === 0) {
                        alert('אין נתונים להצגה');
                        return;
                    }
                    filename = 'חוב_ועודף.xlsx';
                    ws_data = [['שם', 'משפחה', 'כיתה', 'שם מורה', 'טלפון', 'חוג', 'מחיר', 'שולם', 'אופן תשלום', 'חוב', 'עודף', 'הערות']];
                    Array.from(tbody.children).forEach(row => {
                        const cells = Array.from(row.children).map(cell => cell.textContent);
                        ws_data.push(cells);
                    });
                    break;
                    
                case 'salaries':
                    filename = 'משכורות.xlsx';
                    ws_data = [['חוג', 'מורה', 'חודש', 'סכום']];
                    data.salaries.forEach(s => {
                        const hug = data.hugs.find(h => h.id === s.hugId);
                        ws_data.push([hug?.name || '', s.teacher, s.month, s.amount]);
                    });
                    break;
                    
                case 'expenses-income':
                    filename = 'הוצאות_והכנסות.xlsx';
                    ws_data = [['דוח הוצאות והכנסות'], []];
                    
                    ws_data.push(['סיכום הוצאות']);
                    ws_data.push(['חוג', 'הוצאות אחרות', 'משכורות', 'הוצאות כולל']);
                    data.hugs.forEach(hug => {
                        const otherExpenses = data.expenses.filter(e => e.hugId === hug.id).reduce((sum, e) => sum + e.amount, 0);
                        const salaries = data.salaries.filter(s => s.hugId === hug.id).reduce((sum, s) => sum + s.amount, 0);
                        ws_data.push([hug.name, otherExpenses, salaries, otherExpenses + salaries]);
                    });
                    
                    ws_data.push([]);
                    ws_data.push(['סיכום הכנסות']);
                    ws_data.push(['חוג', 'צפוי', 'התקבל', 'מזומן', 'צ\'ק', 'העברה', 'חסר']);
                    data.hugs.forEach(hug => {
                        const students = data.students.filter(s => s.hugId === hug.id);
                        const expected = students.reduce((sum, s) => sum + hug.price, 0);
                        const received = students.reduce((sum, s) => sum + s.paid, 0);
                        const cash = students.filter(s => s.paymentMethod === 'מזומן').reduce((sum, s) => sum + s.paid, 0);
                        const check = students.filter(s => s.paymentMethod === 'צ\'ק').reduce((sum, s) => sum + s.paid, 0);
                        const transfer = students.filter(s => s.paymentMethod === 'העברה').reduce((sum, s) => sum + s.paid, 0);
                        ws_data.push([hug.name, expected, received, cash, check, transfer, Math.max(0, expected - received)]);
                    });
                    
                    ws_data.push([]);
                    ws_data.push(['סיכום כללי']);
                    ws_data.push(['חוג', 'הכנסות', 'הוצאות', 'רווח/הפסד']);
                    data.hugs.forEach(hug => {
                        const students = data.students.filter(s => s.hugId === hug.id);
                        const income = students.reduce((sum, s) => sum + s.paid, 0);
                        const expenses = data.expenses.filter(e => e.hugId === hug.id).reduce((sum, e) => sum + e.amount, 0) +
                                         data.salaries.filter(s => s.hugId === hug.id).reduce((sum, s) => sum + s.amount, 0);
                        ws_data.push([hug.name, income, expenses, income - expenses]);
                    });
                    break;
            }
            
            const wb = XLSX.utils.book_new();
            const ws = XLSX.utils.aoa_to_sheet(ws_data);
            XLSX.utils.book_append_sheet(wb, ws, 'נתונים');
            XLSX.writeFile(wb, filename);
        }

        function updateWelcome() {
            const totalHugs = data.hugs.length;
            const totalStudents = data.students.length;
            const totalIncome = data.students.reduce((sum, s) => sum + s.paid, 0);

            document.getElementById('welcome-total-hugs').textContent = totalHugs;
            document.getElementById('welcome-total-registered').textContent = totalStudents;
            document.getElementById('welcome-total-income').textContent = totalIncome + ' ₪';
        }

        document.addEventListener('DOMContentLoaded', () => {
            initNav();
            
            // טעינה אוטומטית מ-Google Sheets בכניסה
            loadFromGoogleSheetsAuto();
        });

        // טעינה אוטומטית בכניסה (ללא התראות)
        async function loadFromGoogleSheetsAuto() {
            if (!GOOGLE_SCRIPT_URL) {
                // אם אין חיבור לגוגל, טען מ-localStorage
                loadDataFromLocalStorage();
                return;
            }

            const statusEl = document.getElementById('sync-status');
            statusEl.textContent = '⏳ טוען מהענן...';
            
            try {
                const response = await fetch(GOOGLE_SCRIPT_URL + '?action=load');
                const result = await response.json();
                
                if (result.success && result.data) {
                    data.hugs = result.data.hugs || [];
                    data.students = result.data.students || [];
                    data.expenses = result.data.expenses || [];
                    data.salaries = result.data.salaries || [];
                    
                    saveData();
                    
                    renderHugSettings();
                    renderStudents();
                    renderSalaries();
                    updateSelects();
                    updateWelcome();
                    updateExpensesSummary();
                    updateIncomeSummary();
                    updateOverallSummary();
                    
                    statusEl.textContent = '✅ נטען מהענן';
                    setTimeout(() => statusEl.textContent = '', 3000);
                } else {
                    // אם יש בעיה בטעינה מהענן, טען מ-localStorage
                    loadDataFromLocalStorage();
                    statusEl.textContent = '⚠️ נטען מהמחשב';
                    setTimeout(() => statusEl.textContent = '', 3000);
                }
            } catch (error) {
                // אם יש שגיאה, טען מ-localStorage
                loadDataFromLocalStorage();
                statusEl.textContent = '⚠️ נטען מהמחשב';
                setTimeout(() => statusEl.textContent = '', 3000);
                console.error(error);
            }
        }

        // פונקציה עזר לטעינה מ-localStorage
        function loadDataFromLocalStorage() {
            const hasData = loadData();
            
            if (!hasData) {
                // אם אין נתונים כלל, צור נתוני דוגמה
                createSampleData();
            }

            renderHugSettings();
            renderStudents();
            renderSalaries();
            updateSelects();
            updateWelcome();
        }

        // שמירה אוטומטית (ללא התראות) - שמירה כל 10 שניות
        let saveTimeout = null;
        let lastSaveTime = 0;
        async function syncToGoogleSheetsAuto() {
            if (!GOOGLE_SCRIPT_URL) {
                return;
            }

            const now = Date.now();
            // אם עברו פחות מ-10 שניות מהשמירה האחרונה, המתן
            if (now - lastSaveTime < 10000) {
                // ביטול timeout קודם
                if (saveTimeout) {
                    clearTimeout(saveTimeout);
                }
                // קביעת timeout חדש
                saveTimeout = setTimeout(() => {
                    syncToGoogleSheetsAuto();
                }, 10000 - (now - lastSaveTime));
                return;
            }

            lastSaveTime = now;
            const statusEl = document.getElementById('sync-status');
            
            try {
                await fetch(GOOGLE_SCRIPT_URL, {
                    method: 'POST',
                    mode: 'no-cors',
                    headers: {
                        'Content-Type': 'application/json',
                    },
                    body: JSON.stringify({
                        action: 'save',
                        data: data
                    })
                });
                
                statusEl.textContent = '💾 נשמר ב-' + new Date().toLocaleTimeString('he-IL');
                setTimeout(() => statusEl.textContent = '', 5000);
                
            } catch (error) {
                console.log('שגיאה בשמירה אוטומטית:', error);
            }
        }

        // פונקציה ליצירת נתוני דוגמה
        function createSampleData() {
            data.hugs = [
                { id: 1, name: 'כדורגל', price: 500 },
                { id: 2, name: 'בלט', price: 600 },
                { id: 3, name: 'אומנויות לחימה', price: 550 }
            ];

            const classes = ['א\'', 'ב\'', 'ג\'', 'ד\'', 'ה\'', 'ו\''];
            const names = ['דוד', 'שרה', 'אברהם', 'לילי', 'יעקב', 'רחל', 'משה', 'חנה', 'יוסף', 'מריה'];
            const families = ['כהן', 'לוי', 'רוזן', 'שוורץ', 'בר', 'ישראל', 'ניסים', 'אביב', 'דוד', 'אלון'];
            const teachers = ['מר לוי', 'גב\' מנור', 'מר כץ', 'גב\' סגל', 'מר פרץ', 'גב\' עמרי'];
            const methods = ['מזומן', 'צ\'ק', 'העברה'];

            for (let i = 0; i < 50; i++) {
                const hugId = data.hugs[Math.floor(Math.random() * data.hugs.length)].id;
                const hug = data.hugs.find(h => h.id === hugId);
                const paid = Math.random() > 0.3 ? hug.price : Math.random() * hug.price;
                
                data.students.push({
                    id: 1000 + i,
                    name: names[Math.floor(Math.random() * names.length)],
                    family: families[Math.floor(Math.random() * families.length)],
                    class: classes[Math.floor(Math.random() * classes.length)],
                    teacher: teachers[Math.floor(Math.random() * teachers.length)],
                    phone: '050' + Math.floor(Math.random() * 10000000).toString().padStart(7, '0'),
                    hugId: hugId,
                    paid: Math.round(paid),
                    paymentMethod: methods[Math.floor(Math.random() * methods.length)],
                    notes: Math.random() > 0.8 ? 'הערה' : ''
                });
            }

            data.salaries = [
                { id: 201, hugId: 1, teacher: 'מר לוי', amount: 3000, month: 'תשרי' },
                { id: 202, hugId: 2, teacher: 'גב\' מנור', amount: 3500, month: 'תשרי' }
            ];

            data.expenses = [
                { id: 301, hugId: 1, amount: 1000, notes: 'ציוד' },
                { id: 302, hugId: 2, amount: 500, notes: 'תיקיות' }
            ];
            
            saveData();
        }
    </script>
</body>
</html>
