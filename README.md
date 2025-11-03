<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Многофункциональный Калькулятор</title>
<style>
  body {
    font-family: Arial, sans-serif;
    background-color: #111;
    color: #fff;
    margin: 0;
    padding: 20px;
    transition: background 0.3s, color 0.3s;
  }
  body.light { background-color: #f0f0f0; color: #000; }
  .header { display: flex; justify-content: space-between; align-items: center; }
  button { padding: 6px 10px; margin-left: 5px; cursor: pointer; border-radius: 4px; border: none; }
  .tabs { margin-top: 20px; display: flex; gap: 6px; }
  .tab { flex: 1; text-align: center; padding: 10px; cursor: pointer; background: #333; border-radius: 4px; }
  .tab.active { background: #555; }
  .tab-content { margin-top: 20px; display: none; }
  .tab-content.active { display: block; }
  input, select { padding: 8px; margin: 5px 0; width: 100%; box-sizing: border-box; border-radius: 4px; border: none; }
  .history { margin-top: 10px; font-size: 14px; background: #222; padding: 10px; border-radius: 6px; max-height: 200px; overflow-y: auto; }
  label.unit-label { font-size: 13px; display:block; margin-top:4px; }
  .controls { margin-top: 10px; display:flex; gap:5px; flex-wrap: wrap; }
  /* Экран выбора языка */
  #languageSelectScreen {
    position: fixed;
    inset: 0;
    background: rgba(0,0,0,0.9);
    display: flex;
    justify-content: center;
    align-items: center;
    flex-direction: column;
    z-index: 9999;
  }
  #languageSelectScreen h2 { margin-bottom: 20px; }
  .lang-option {
    padding: 10px 20px;
    margin: 8px;
    border-radius: 8px;
    cursor: pointer;
    background: #333;
    color: #fff;
  }
  .lang-option:hover { background: #555; }
</style>
</head>
<body>

<!-- Экран выбора языка -->
<div id="languageSelectScreen">
  <h2>Выберите язык / Dili seçin / Choose language</h2>
  <div class="lang-option" onclick="setLanguage('ru')">Русский 🇷🇺</div>
  <div class="lang-option" onclick="setLanguage('az')">Azərbaycan 🇦🇿</div>
  <div class="lang-option" onclick="setLanguage('en')">English 🇬🇧</div>
</div>

<!-- Основной интерфейс калькулятора -->
<div id="calculatorApp" style="display:none;">
  <div class="header">
    <div>
      <button onclick="toggleTheme()" id="themeBtn">Сменить тему</button>
      <button onclick="toggleLang()" id="langBtn">Сменить язык</button>
    </div>
  </div>

  <div class="tabs">
    <div class="tab active" onclick="showTab('basic')" id="tabBasic">Обычный</div>
    <div class="tab" onclick="showTab('percent')" id="tabPercent">Процентный</div>
    <div class="tab" onclick="showTab('utility')" id="tabUtility">Коммунальный</div>
  </div>

  <!-- Обычный калькулятор -->
  <div id="basic" class="tab-content active">
    <input type="text" id="basicInput" placeholder="Введите выражение, например: 2 + 2 × 2">
    <button onclick="calculateBasic()" id="calcBtn">=</button>
    <div id="basicResult"></div>
    <div class="controls">
      <button onclick="clearHistory('basicHistory')" id="clearHistoryBtn">Очистить историю</button>
      <button onclick="saveHistory('basicHistory')" id="saveHistoryBtn">Сохранить историю</button>
    </div>
    <div class="history" id="basicHistory"></div>
  </div>

  <!-- Процентный -->
  <div id="percent" class="tab-content">
    <input type="number" id="percentValue" placeholder="Сумма">
    <input type="number" id="percentPercent" placeholder="Процент">
    <div id="percentResults">
      <div id="percentSumLabel">Процентная сумма: <span id="percentSum">0</span></div>
      <div id="percentTotalLabel">Общая сумма: <span id="percentTotal">0</span></div>
    </div>
    <div class="controls">
      <button onclick="clearHistory('percentHistory')" id="clearHistoryBtn2">Очистить историю</button>
      <button onclick="saveHistory('percentHistory')" id="saveHistoryBtn2">Сохранить историю</button>
    </div>
    <div class="history" id="percentHistory"></div>
  </div>

  <!-- Коммунальный -->
  <div id="utility" class="tab-content">
    <label for="utilityType" id="utilityLabel">Выберите услугу:</label>
    <select id="utilityType" onchange="onUtilityTypeChange()">
      <option value="water">Вода</option>
      <option value="electric">Электричество</option>
      <option value="gas">Газ</option>
    </select>
    <input type="number" id="utilityUnits" placeholder="Введите объем" step="any" min="0">
    <label class="unit-label" id="utilityUnitLabel">Единицы: куб. м</label>
    <input type="number" id="utilityRate" placeholder="Цена за единицу (необязательно)" step="any" min="0">
    <div id="utilityResults">
      <div id="utilityUnitsLabel">Итого (единиц): <span id="utilityResultUnits">0</span></div>
      <div id="utilityCostLabel">Итого (стоимость): <span id="utilityResultCost">—</span></div>
    </div>
    <button onclick="calculateUtility()" id="utilityCalcBtn">Посчитать</button>
    <div class="controls">
      <button onclick="clearHistory('utilityHistory')" id="clearHistoryBtn3">Очистить историю</button>
      <button onclick="saveHistory('utilityHistory')" id="saveHistoryBtn3">Сохранить историю</button>
    </div>
    <div class="history" id="utilityHistory"></div>
  </div>
</div>

<script>
let lang = 'ru';
const langs = ['ru', 'az', 'en'];

// Переводы
const text = {
  theme: {ru:'Сменить тему', az:'Mövzunu dəyiş', en:'Toggle Theme'},
  lang: {ru:'Сменить язык', az:'Dili dəyiş', en:'Change Language'},
  tabs: {
    basic:{ru:'Обычный', az:'Adi', en:'Basic'},
    percent:{ru:'Процентный', az:'Faiz', en:'Percent'},
    utility:{ru:'Коммунальный', az:'Kommunal', en:'Utility'}
  },
  calc: {ru:'=', az:'=', en:'='},
  clear: {ru:'Очистить историю', az:'Tarixi sil', en:'Clear History'},
  save: {ru:'Сохранить историю', az:'Tarixi saxla', en:'Save History'},
  percentSum:{ru:'Процентная сумма', az:'Faiz məbləği', en:'Percent Sum'},
  percentTotal:{ru:'Общая сумма', az:'Ümumi məbləğ', en:'Total'},
  utilityLabel:{ru:'Выберите услугу:', az:'Xidməti seçin:', en:'Select Service:'},
  calcBtn:{ru:'Посчитать', az:'Hesabla', en:'Calculate'},
  error:{ru:'Ошибка', az:'Səhv', en:'Error'},
  placeholderBasic:{
    ru:'Введите выражение, например: 2 + 2 × 2',
    az:'Məsələn ifadə daxil edin: 2 + 2 × 2',
    en:'Enter expression, e.g.: 2 + 2 × 2'
  },
  utilityOptions:{
    water:{ru:'Вода', az:'Su', en:'Water'},
    electric:{ru:'Электричество', az:'Elektrik', en:'Electricity'},
    gas:{ru:'Газ', az:'Qaz', en:'Gas'}
  },
  units:{
    water:{ru:'Единицы: куб. м', az:'Vahidlər: m³', en:'Units: m³'},
    electric:{ru:'Единицы: кВт·ч', az:'Vahidlər: kVt·s', en:'Units: kWh'},
    gas:{ru:'Единицы: куб. м', az:'Vahidlər: m³', en:'Units: m³'}
  },
  inputPlace:{
    water:{ru:'Введите кубы (м³)', az:'M³ daxil edin', en:'Enter m³'},
    electric:{ru:'Введите киловатт-часы (кВт·ч)', az:'kVt·s daxil edin', en:'Enter kWh'},
    gas:{ru:'Введите кубы (м³)', az:'M³ daxil edin', en:'Enter m³'}
  },
  results:{
    units:{ru:'Итого (единиц)', az:'Cəmi (vahid)', en:'Total (units)'},
    cost:{ru:'Итого (стоимость)', az:'Ümumi xərc', en:'Total (cost)'}
  }
};

// Выбор языка при запуске
function setLanguage(selectedLang){
  lang = selectedLang;
  document.getElementById('languageSelectScreen').style.display = 'none';
  document.getElementById('calculatorApp').style.display = 'block';
  applyTranslations();
}

function toggleLang() {
  let i = langs.indexOf(lang);
  lang = langs[(i + 1) % langs.length];
  applyTranslations();
}

function applyTranslations() {
  document.getElementById('themeBtn').innerText = text.theme[lang];
  document.getElementById('langBtn').innerText = text.lang[lang];
  document.getElementById('tabBasic').innerText = text.tabs.basic[lang];
  document.getElementById('tabPercent').innerText = text.tabs.percent[lang];
  document.getElementById('tabUtility').innerText = text.tabs.utility[lang];
  document.getElementById('calcBtn').innerText = text.calc[lang];
  document.getElementById('clearHistoryBtn').innerText = text.clear[lang];
  document.getElementById('saveHistoryBtn').innerText = text.save[lang];
  document.getElementById('clearHistoryBtn2').innerText = text.clear[lang];
  document.getElementById('saveHistoryBtn2').innerText = text.save[lang];
  document.getElementById('clearHistoryBtn3').innerText = text.clear[lang];
  document.getElementById('saveHistoryBtn3').innerText = text.save[lang];
  document.getElementById('percentSumLabel').childNodes[0].textContent = text.percentSum[lang] + ': ';
  document.getElementById('percentTotalLabel').childNodes[0].textContent = text.percentTotal[lang] + ': ';
  document.getElementById('utilityLabel').innerText = text.utilityLabel[lang];
  document.getElementById('utilityCalcBtn').innerText = text.calcBtn[lang];
  document.getElementById('basicInput').placeholder = text.placeholderBasic[lang];

  document.querySelector('#utilityType option[value="water"]').innerText = text.utilityOptions.water[lang];
  document.querySelector('#utilityType option[value="electric"]').innerText = text.utilityOptions.electric[lang];
  document.querySelector('#utilityType option[value="gas"]').innerText = text.utilityOptions.gas[lang];
  onUtilityTypeChange();
}

function toggleTheme() {
  document.body.classList.toggle('light');
}

function showTab(id) {
  document.querySelectorAll('.tab').forEach(t => t.classList.remove('active'));
  document.querySelectorAll('.tab-content').forEach(c => c.classList.remove('active'));
  document.getElementById('tab' + id.charAt(0).toUpperCase() + id.slice(1)).classList.add('active');
  document.getElementById(id).classList.add('active');
}

function sanitizeExpression(expr) {
  if (typeof expr !== 'string') return '';
  return expr.replace(/×|x/gi, '*').replace(/÷/g, '/').replace(/,/g, '.').replace(/\^/g, '**').replace(/[^0-9+\-*/().%eE\*\s]/g, '');
}

function calculateBasic() {
  const inputRaw = document.getElementById('basicInput').value || '';
  const expr = sanitizeExpression(inputRaw);
  try {
    const result = eval(expr);
    if (result === undefined || Number.isNaN(result)) throw new Error();
    document.getElementById('basicResult').innerText = result;
    addHistory('basicHistory', `${inputRaw} = ${result}`);
  } catch {
    document.getElementById('basicResult').innerText = text.error[lang];
  }
}

document.getElementById('percentValue').addEventListener('input', calculatePercent);
document.getElementById('percentPercent').addEventListener('input', calculatePercent);

function calculatePercent() {
  const value = parseFloat(document.getElementById('percentValue').value) || 0;
  const percent = parseFloat(document.getElementById('percentPercent').value) || 0;
  const percentSum = (value * percent) / 100;
  const total = value + percentSum;
  document.getElementById('percentSum').innerText = percentSum.toFixed(2);
  document.getElementById('percentTotal').innerText = total.toFixed(2);
  if (value || percent)
    addHistory('percentHistory', `${text.percentSum[lang]}: ${percentSum.toFixed(2)}, ${text.percentTotal[lang]}: ${total.toFixed(2)}`);
}

function onUtilityTypeChange() {
  const type = document.getElementById('utilityType').value;
  const unitLabel = document.getElementById('utilityUnitLabel');
  const unitsInput = document.getElementById('utilityUnits');
  unitLabel.innerText = text.units[type][lang];
  unitsInput.placeholder = text.inputPlace[type][lang];
}

function calculateUtility() {
  const type = document.getElementById('utilityType').value;
  const units = parseFloat(document.getElementById('utilityUnits').value) || 0;
  const rate = parseFloat(document.getElementById('utilityRate').value);
  const unitLabel = text.units[type][lang].split(': ')[1];
  const cost = (!isNaN(rate)) ? (units * rate) : null;
  document.getElementById('utilityResultUnits').innerText = `${units.toFixed(2)} ${unitLabel}`;
  document.getElementById('utilityResultCost').innerText = cost === null ? '—' : cost.toFixed(2);
  addHistory('utilityHistory', `${text.results.units[lang]}: ${units.toFixed(2)} ${unitLabel}` + (cost !== null ? ` → ${text.results.cost[lang]}: ${cost.toFixed(2)}` : ''));
}

function addHistory(id, textLine) {
  const history = document.getElementById(id);
  const time = new Date().toLocaleTimeString();
  history.innerHTML = `[${time}] ${textLine}<br>` + history.innerHTML;  
}

function clearHistory(id) {
  document.getElementById(id).innerHTML = '';
}

function saveHistory(id) {
  const history = document.getElementById(id).innerText;
  if (!history) return alert(lang === 'ru' ? 'История пуста' : lang === 'az' ? 'Tarix boşdur' : 'History is empty');
  const blob = new Blob([history], {type: 'text/plain'});
  const link = document.createElement('a');
  link.href = URL.createObjectURL(blob);
  link.download = `${id}_history.txt`;
  link.click();
}
</script>
</body>
</html>
