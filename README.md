<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
<meta name="apple-mobile-web-app-capable" content="yes">
<meta name="mobile-web-app-capable" content="yes">
<meta name="theme-color" content="#1a0533">
<title>Тест: HTML и компьютерные сети</title>
<style>
:root{
  --bg:#1a0533;--surface:#2d0f52;--surface2:#3d1668;--border:#5a2d8a;
  --accent:#c084fc;--accent2:#a855f7;--accentd:#7c3aed;
  --correct:#34d399;--wrong:#f87171;--warn:#fbbf24;
  --text:#f3e8ff;--muted:#a78bca;--radius:14px;
  --font:-apple-system,"SF Pro Display","Helvetica Neue",Arial,sans-serif;
  --st:env(safe-area-inset-top,0px);--sb:env(safe-area-inset-bottom,0px);
}
*{box-sizing:border-box;margin:0;padding:0;-webkit-tap-highlight-color:transparent}
html{height:100%;-webkit-text-size-adjust:100%}
body{height:100%;background:var(--bg);color:var(--text);font-family:var(--font);overflow:hidden}
body::before{content:"";position:fixed;inset:0;
  background:radial-gradient(ellipse at 20% 20%,rgba(168,85,247,0.15) 0%,transparent 60%),
             radial-gradient(ellipse at 80% 80%,rgba(192,132,252,0.1) 0%,transparent 60%);
  pointer-events:none;z-index:0}
.screen{position:fixed;inset:0;z-index:1;display:none;flex-direction:column}
.screen.active{display:flex}

/* START */
#start-screen{align-items:center;justify-content:center;text-align:center;
  padding:calc(1.5rem + var(--st)) 1.25rem calc(1.5rem + var(--sb));
  overflow-y:auto;-webkit-overflow-scrolling:touch}
.badge{display:inline-flex;align-items:center;gap:8px;
  background:rgba(192,132,252,0.12);border:1px solid rgba(192,132,252,0.35);
  border-radius:100px;padding:6px 18px;margin-bottom:1.5rem;
  font-size:11px;color:var(--accent);letter-spacing:2px;text-transform:uppercase;font-weight:600}
.dot{width:7px;height:7px;border-radius:50%;background:var(--accent);animation:pulse 2s infinite}
@keyframes pulse{0%,100%{opacity:1;transform:scale(1)}50%{opacity:0.4;transform:scale(0.7)}}
.s-title{font-size:clamp(22px,8vw,46px);font-weight:800;line-height:1.1;margin-bottom:0.75rem;
  background:linear-gradient(135deg,#e9d5ff,#c084fc,#a855f7);
  -webkit-background-clip:text;-webkit-text-fill-color:transparent;background-clip:text}
.s-sub{font-size:14px;color:var(--muted);margin-bottom:2rem;line-height:1.7}
.igrid{display:grid;grid-template-columns:1fr 1fr;gap:10px;width:100%;max-width:320px;margin:0 auto 2rem}
.ic{background:rgba(255,255,255,0.05);border:1px solid rgba(192,132,252,0.2);
  border-radius:var(--radius);padding:0.9rem 0.6rem;text-align:center}
.ic-icon{font-size:22px;margin-bottom:5px}
.ic-val{font-size:20px;font-weight:700;color:var(--accent);margin-bottom:3px}
.ic-lbl{font-size:10px;color:var(--muted);text-transform:uppercase;letter-spacing:1px;font-weight:600}
.btn-go{display:flex;align-items:center;justify-content:center;gap:10px;
  background:linear-gradient(135deg,#a855f7,#7c3aed);color:#fff;
  font-size:15px;font-weight:700;border:none;border-radius:100px;
  padding:16px;cursor:pointer;min-height:54px;width:100%;max-width:300px;
  box-shadow:0 8px 32px rgba(168,85,247,0.4);touch-action:manipulation}
.btn-go:active{opacity:0.85;transform:scale(0.97)}

/* QUIZ */
#quiz-screen{background:var(--bg)}
.topbar{flex-shrink:0;background:var(--surface);border-bottom:1px solid var(--border);
  padding:calc(10px + var(--st)) 1rem 10px}
.topbar-r1{display:flex;align-items:center;justify-content:space-between;margin-bottom:8px}
.top-label{font-size:12px;font-weight:700;color:var(--muted);text-transform:uppercase;letter-spacing:1px}
.timer{display:flex;align-items:center;gap:5px;
  background:rgba(255,255,255,0.07);border:1px solid var(--border);
  border-radius:100px;padding:5px 14px}
.timer.warn{border-color:var(--warn);background:rgba(251,191,36,0.1)}
.timer.danger{border-color:var(--wrong);background:rgba(248,113,113,0.15);animation:tblink 1s infinite}
@keyframes tblink{0%,100%{opacity:1}50%{opacity:0.45}}
.t-val{font-size:15px;font-weight:700;letter-spacing:2px;min-width:50px;text-align:center}
.timer.warn .t-val{color:var(--warn)}
.timer.danger .t-val{color:var(--wrong)}
.prog-row{display:flex;align-items:center;gap:10px}
.q-cnt{font-size:12px;font-weight:700;color:var(--accent);white-space:nowrap;min-width:40px}
.pbar{flex:1;height:5px;background:rgba(255,255,255,0.1);border-radius:3px;overflow:hidden}
.pfill{height:100%;background:linear-gradient(90deg,#a855f7,#7c3aed);border-radius:3px;transition:width 0.3s}
.qbody{flex:1;overflow-y:auto;-webkit-overflow-scrolling:touch;padding:1rem}
.qcard{background:var(--surface);border:1px solid var(--border);border-radius:var(--radius);padding:1.25rem}
.qlabel{font-size:11px;font-weight:700;color:var(--accent);text-transform:uppercase;letter-spacing:1.5px;margin-bottom:10px}
.qtext{font-size:15px;line-height:1.65;color:var(--text);margin-bottom:1.25rem;font-weight:500}
.opts{display:flex;flex-direction:column;gap:9px}
.opt{display:flex;align-items:flex-start;gap:12px;padding:13px 14px;
  background:rgba(255,255,255,0.04);border:1.5px solid rgba(255,255,255,0.1);
  border-radius:12px;cursor:pointer;touch-action:manipulation;
  -webkit-user-select:none;user-select:none;min-height:50px}
.opt:active{background:rgba(168,85,247,0.1);border-color:rgba(192,132,252,0.5)}
.opt.sel{border-color:var(--accent);background:rgba(168,85,247,0.12)}
.ol{font-size:11px;font-weight:800;min-width:26px;height:26px;border-radius:7px;
  display:flex;align-items:center;justify-content:center;
  background:rgba(255,255,255,0.08);color:var(--muted);flex-shrink:0;margin-top:1px}
.opt.sel .ol{background:var(--accent2);color:#fff}
.ot{font-size:14px;color:var(--text);line-height:1.5;padding-top:3px;word-break:break-word}
.botnav{flex-shrink:0;background:var(--surface);border-top:1px solid var(--border);
  padding:10px 1rem calc(10px + var(--sb))}
.botnav-inner{display:flex;gap:10px;max-width:640px;margin:0 auto}
.btn-back{flex:1;padding:13px;border:1.5px solid var(--border);border-radius:100px;
  background:transparent;color:var(--muted);font-size:13px;font-weight:600;
  cursor:pointer;touch-action:manipulation;min-height:48px}
.btn-back:active{background:rgba(255,255,255,0.05)}
.btn-nxt{flex:2;padding:13px;background:linear-gradient(135deg,#a855f7,#7c3aed);
  color:#fff;font-size:14px;font-weight:700;border:none;border-radius:100px;
  cursor:pointer;touch-action:manipulation;min-height:48px;
  box-shadow:0 4px 20px rgba(168,85,247,0.3)}
.btn-nxt:active{opacity:0.85;transform:scale(0.97)}
.btn-nxt.finish{background:linear-gradient(135deg,#34d399,#059669);box-shadow:0 4px 20px rgba(52,211,153,0.3)}

/* RESULT */
#result-screen{overflow-y:auto;-webkit-overflow-scrolling:touch;
  padding:calc(1.5rem + var(--st)) 1rem calc(1.5rem + var(--sb));align-items:center}
.rwrap{max-width:600px;width:100%}
.rhead{text-align:center;margin-bottom:1.75rem}
.rgrade{font-size:clamp(30px,10vw,58px);font-weight:800;margin-bottom:0.5rem;line-height:1}
.rgrade.excellent{background:linear-gradient(135deg,#34d399,#059669);-webkit-background-clip:text;-webkit-text-fill-color:transparent;background-clip:text}
.rgrade.good{background:linear-gradient(135deg,#c084fc,#7c3aed);-webkit-background-clip:text;-webkit-text-fill-color:transparent;background-clip:text}
.rgrade.ok{color:var(--warn)}.rgrade.fail{color:var(--wrong)}
.rsub{font-size:13px;color:var(--muted);font-weight:600;letter-spacing:1px;text-transform:uppercase}
.sgrid{display:grid;grid-template-columns:1fr 1fr;gap:10px;margin-bottom:1.5rem}
.sc{background:var(--surface);border:1px solid var(--border);border-radius:var(--radius);padding:1rem;text-align:center}
.sv{font-size:28px;font-weight:800;margin-bottom:3px}
.sv.g{color:var(--correct)}.sv.r{color:var(--wrong)}.sv.b{color:var(--accent)}.sv.m{color:var(--muted)}
.sl{font-size:10px;color:var(--muted);text-transform:uppercase;letter-spacing:1px;font-weight:600}
.rbtns{display:flex;flex-direction:column;gap:10px;margin-bottom:1.5rem}
.btn-new{display:flex;align-items:center;justify-content:center;gap:8px;
  background:linear-gradient(135deg,#a855f7,#7c3aed);color:#fff;
  font-size:14px;font-weight:700;border:none;border-radius:100px;
  padding:16px;cursor:pointer;touch-action:manipulation;min-height:52px;
  box-shadow:0 4px 20px rgba(168,85,247,0.35)}
.btn-new:active{opacity:0.85;transform:scale(0.97)}
.btn-err{display:flex;align-items:center;justify-content:center;
  background:transparent;color:var(--accent);font-size:13px;font-weight:600;
  border:1.5px solid var(--border);border-radius:100px;
  padding:14px;cursor:pointer;touch-action:manipulation;min-height:48px}
.btn-err:active{background:rgba(255,255,255,0.05)}
.rsep{display:flex;align-items:center;gap:10px;font-size:11px;font-weight:700;
  color:var(--muted);text-transform:uppercase;letter-spacing:2px;margin-bottom:1rem}
.rsep::after{content:"";flex:1;height:1px;background:var(--border)}
.rvc{background:var(--surface);border:1px solid var(--border);border-radius:var(--radius);
  padding:1rem;margin-bottom:8px;word-break:break-word}
.rvc.ok{border-left:3px solid var(--correct)}.rvc.err{border-left:3px solid var(--wrong)}.rvc.skip{border-left:3px solid var(--muted)}
.rvq{font-size:13px;color:var(--text);margin-bottom:8px;line-height:1.6;font-weight:500}
.rva{display:flex;align-items:flex-start;gap:7px;font-size:12px;padding:6px 10px;border-radius:8px;margin-top:4px;line-height:1.5}
.rva.aok{background:rgba(52,211,153,0.1);color:var(--correct)}
.rva.aerr{background:rgba(248,113,113,0.1);color:var(--wrong)}
.rva.ask{background:rgba(255,255,255,0.05);color:var(--muted)}
.rtag{font-size:9px;font-weight:800;padding:2px 6px;border-radius:4px;flex-shrink:0;margin-top:2px;white-space:nowrap}
.aok .rtag{background:var(--correct);color:#052e16}
.aerr .rtag{background:var(--wrong);color:#fff}
.ask .rtag{background:var(--muted);color:#fff}

/* MODAL */
.modal-bg{display:none;position:fixed;inset:0;z-index:200;
  background:rgba(26,5,51,0.85);align-items:flex-end;justify-content:center}
.modal-bg.show{display:flex}
.modal{background:var(--surface);border:1px solid var(--border);
  border-radius:20px 20px 0 0;padding:1.5rem 1.25rem calc(1.5rem + var(--sb));
  width:100%;max-width:480px;text-align:center}
.modal h3{font-size:18px;font-weight:700;margin-bottom:0.75rem;color:var(--text)}
.modal p{font-size:14px;color:var(--muted);margin-bottom:1.5rem;line-height:1.6}
.modal-btns{display:flex;flex-direction:column;gap:10px}
.mbtn-y{padding:14px;background:linear-gradient(135deg,#34d399,#059669);
  color:#fff;font-size:14px;font-weight:700;border:none;border-radius:100px;
  cursor:pointer;touch-action:manipulation;min-height:50px}
.mbtn-y:active{opacity:0.85}
.mbtn-n{padding:14px;background:transparent;color:var(--muted);
  font-size:14px;font-weight:600;border:1.5px solid var(--border);border-radius:100px;
  cursor:pointer;touch-action:manipulation;min-height:50px}
.mbtn-n:active{background:rgba(255,255,255,0.05)}

/* TIMEOUT */
#tovl{display:none;position:fixed;inset:0;z-index:300;
  background:rgba(26,5,51,0.97);align-items:center;justify-content:center;
  flex-direction:column;text-align:center;padding:2rem}
#tovl.show{display:flex}
.to-icon{font-size:64px;margin-bottom:1rem;animation:shake .5s .1s both}
@keyframes shake{0%,100%{transform:translateX(0)}25%{transform:translateX(-10px)}75%{transform:translateX(10px)}}
.to-title{font-size:clamp(22px,7vw,42px);font-weight:800;color:var(--wrong);margin-bottom:0.5rem}
.to-sub{font-size:14px;color:var(--muted);margin-bottom:2rem;line-height:1.6}
</style>
</head>
<body>

<div id="start-screen" class="screen active">
  <div class="badge"><span class="dot"></span>Экзаменационный тест</div>
  <h1 class="s-title">HTML и компьютерные сети</h1>
  <p class="s-sub">20 случайных вопросов из базы 200 вопросов</p>
  <div class="igrid">
    <div class="ic"><div class="ic-icon">📋</div><div class="ic-val">20</div><div class="ic-lbl">Вопросов</div></div>
    <div class="ic"><div class="ic-icon">⏱</div><div class="ic-val">40:00</div><div class="ic-lbl">Время</div></div>
    <div class="ic"><div class="ic-icon">🗂</div><div class="ic-val">200</div><div class="ic-lbl">База</div></div>
    <div class="ic"><div class="ic-icon">🔀</div><div class="ic-val">∞</div><div class="ic-lbl">Случайно</div></div>
  </div>
  <button class="btn-go" onclick="startQuiz()">▶ Начать тест</button>
</div>

<div id="quiz-screen" class="screen">
  <div class="topbar">
    <div class="topbar-r1">
      <span class="top-label">Тест</span>
      <div class="timer" id="timer"><span>⏱</span><span class="t-val" id="tval">40:00</span></div>
    </div>
    <div class="prog-row">
      <span class="q-cnt" id="qcnt">1 / 20</span>
      <div class="pbar"><div class="pfill" id="pfill" style="width:5%"></div></div>
    </div>
  </div>
  <div class="qbody" id="qbody"><div id="qwrap"></div></div>
  <div class="botnav">
    <div class="botnav-inner">
      <button class="btn-back" id="bbk" onclick="goPrev()">← Назад</button>
      <button class="btn-nxt" id="bnxt" onclick="goNext()">Следующий →</button>
    </div>
  </div>
</div>

<div id="result-screen" class="screen">
  <div class="rwrap">
    <div class="rhead">
      <div class="rgrade" id="rgrade"></div>
      <div class="rsub" id="rsub"></div>
    </div>
    <div class="sgrid" id="sgrid"></div>
    <div class="rbtns">
      <button class="btn-new" onclick="newQuiz()">🔀 Новый тест</button>
      <button class="btn-err" onclick="scrollToReview()">📋 Разбор ошибок</button>
    </div>
    <div class="rsep" id="rsep">Разбор ответов</div>
    <div id="rlist"></div>
    <div style="height:1.5rem"></div>
  </div>
</div>

<div class="modal-bg" id="modal">
  <div class="modal">
    <h3>Завершить тест?</h3>
    <p id="modal-msg">Вы ответили не на все вопросы.</p>
    <div class="modal-btns">
      <button class="mbtn-y" onclick="confirmFinish()">Да, завершить</button>
      <button class="mbtn-n" onclick="closeModal()">Продолжить</button>
    </div>
  </div>
</div>

<div id="tovl">
  <div class="to-icon">⏰</div>
  <div class="to-title">Время вышло!</div>
  <div class="to-sub">40 минут истекли.<br>Результат посчитан автоматически.</div>
  <button class="btn-go" onclick="dismissTimeout()">Посмотреть результат</button>
</div>

<script>
const ALL_Q=[
{q:"Как называется сетевая система, которая позволяет любому компьютеру обмениваться и передавать информацию по всему миру?",o:["Интернет","Сеть","Сервер","Протокол","Мессенджер"]},
{q:"Как называется особый способ соединения компьютеров друг с другом в локальной сети?",o:["Клиент-сервер","Сервер","Интернет-сеть","Протокол","Платеж"]},
{q:"протокол передачи файлов",o:["ФТП",".PTP","LDAP","TCP/IP","VPN"]},
{q:"Какие тексты можно читать на компьютере или другом электронном устройстве?",o:["Гипертекст","Гипермедиа","Гиперссылка","Тексты","Файл"]},
{q:"Ученый, изобретший HTML",o:["Тим Бернерс-Ли","Андрис ван Дам","Тед Нельсон","Тим –Бриттани-Ли","Марко ван Бастен"]},
{q:"Ниже перечислены нестандартные теги:",o:["&lt;hr&gt;, &lt;img&gt;","&lt;html&gt;&lt;/html&gt;,","&lt;hl&gt;&lt;/hl&gt;","&lt;p&gt;&lt;/p&gt;","&lt;https&gt;&lt;/https&gt;"]},
{q:"Какой тег используется для создания заголовка строки заголовка?",o:["&lt;title&gt;&lt;/title&gt;","&lt;body&gt;&lt;/body&gt;","&lt;html&gt;&lt;/html&gt;","&lt;big&gt; &lt;/big&gt;","&lt;name&gt;&lt;/name&gt;"]},
{q:"Какой тег используется для выделения текста жирным шрифтом?",o:["&lt;B&gt;","&lt;I&gt;","&lt;U&gt;","&lt;P&gt;","&lt;S&gt;"]},
{q:"Какой термин ввёл в обиход Тед Нельсон в 1963 году?",o:["Гипертекст","Дескриптор","Ярлык","HTML","Сервер"]},
{q:"Основной текст располагается в теле документа между тегами ........... Замените многоточие соответствующим словом.",o:["&lt;head&gt;&lt;/head&gt;","&lt;html&gt;&lt;/html&gt;","&lt;title&gt;&lt;/title&gt;","&lt;body&gt;&lt;/body&gt;","&lt;air&gt; &lt;/air&gt;"]},
{q:"Какова функция тега &lt;BR&gt;?",o:["Оставьте пустую строку","Кнопка","Выделить текст","Создание рамки","тимбилдинг"]},
{q:"Какой тег используется для установки размера шрифта, превышающего базовый размер шрифта?",o:["&lt;БОЛЬШОЙ&gt;","&lt;BR&gt;","&lt;Подпись&gt;","&lt;HR&gt;","&lt;FR&gt;"]},
{q:"Укажите тег, используемый для разделения текста на абзацы.",o:["&lt;P&gt;&lt;/P&gt;","&lt;H1&gt;","&lt;BR&gt;","&lt;U&gt;","&lt;R&gt;"]},
{q:"Что реализует список в &lt;UL&gt;?",o:["Маркированный список","Пронумерованный список","Список определений","Правильный ответ не показан.","Запланированный список"]},
{q:"Web – Название тега, используемого для создания таблицы в документе.",o:["&lt;таблица&gt;","&lt;Подпись&gt;","&lt;РАМКА&gt;","&lt;ШРИФТ&gt;","&lt;правая&gt;"]},
{q:"Отображение HTML-документов одновременно на странице браузера.",o:["Рамки","Формы","веб-страница","Списки","Серверы"]},
{q:"Укажите атрибут, определяющий количество вертикальных кадров.",o:["столбцы","ряды","цвет","выровнять","основной"]},
{q:"Какова функция атрибута Rows?",o:["Возвращает количество горизонтальных кадров.","Возвращает количество вертикальных кадров.","Возвращает количество горизонтальных фигур","Указывает количество вертикальных фигур","Восстанавливает формы"]},
{q:"Как ещё можно назвать этот тег?",o:["Дескриптор","Код","Веб-тег","Дизайнер","Верхний/нижний колонтитул"]},
{q:"Покажите синтаксис для записи поля пароля.",o:["&lt;input type=\"text\" name \"password\"/&gt;","&lt;input type=\"text\" name \"firstname\"/&gt;","&lt;input type=\"text\" name \"user\"/&gt;","&lt;input type=\"text\" name \"lastname\"/&gt;","&lt;input type=\"text\" name \"person\"/&gt;"]},
{q:"Что такое TCP/IP?",o:["Протокол, контролирующий прием/передачу информации.","программа сортировки информации","сеть хранения информации","Интернет-адрес","Антивирус"]},
{q:"Из скольких частей (чисел) состоит IP-адрес?",o:["4 части (числа), разделённые точкой.","5 чисел, разделённых дефисом.","Из 10 чисел в последовательности","2 цифры","Из 4 сложенных цифр"]},
{q:"Что такое браузер?",o:["Программа на компьютере","Антивирус","Уборщик","Интернет","БАРАН"]},
{q:"Основная функция браузерной программы:",o:["Откройте веб-страницу по введенному адресу.","Управление компьютером","Изобретение новых идей","Скрыть IP-адрес","Написание веб-ссылок"]},
{q:"Какой код используется для отправки электронных писем пользователю в компьютерной сети?",o:["Двоичный","Шестнадцатеричная система счисления","Графический подход","Цифровой","Символический"]},
{q:"Символ, разделяющий две части адреса электронной почты.",o:["@","!","*","Нет.",":"]},
{q:"Из чего состоит адрес почтового сервера?",o:["Из доменов","Из чисел","Из символов","Из писем","Из ничего"]},
{q:"Какой символ разделяет части адреса почтового сервера?",o:[":","*","!","@","Нет."]},
{q:"Что такое FTP?",o:["протокол передачи файлов","программа защиты файлов","Как создать программу","Программа вывода гипертекста","Программа для чтения гипертекста"]},
{q:"Популярные российские поисковые системы:",o:["Рамблер, Яндекс, Апорт","Google, Firefox","Microsoft Edge, Google, Яндекс","Бинг, Яху!","Яндекс, Google, Нигма"]},
{q:"Что такое веб-страница?",o:["Электронный документ в системе WWW","Веб-сайт написан на языке HTTPS.","Документ, расположенный в гипертекстовой системе.","Документ написан в формате HTML.","Документ хранится на жестком диске."]},
{q:"Интернет — это...",o:["крупномасштабная всемирная сеть","локальная сеть","региональная информационно-компьютерная сеть","локальная информационная сеть","корпоративная сеть"]},
{q:"В каком году появился интернет?",o:["1983","1993","1985","1982","1987"]},
{q:"Основные ячейки интернет-сети:",o:["локальная сеть","хост-компьютеры","Волоконно-оптические кабели с очень высокой проводимостью","телефонные линии","телефонные линии"]},
{q:"Стандартный интерфейс CGI выглядит следующим образом:",o:["Реализует серверные приложения, вызываемые по URL-адресу.","Волоконно-оптические кабели с очень высокой проводимостью","состоит из типов компьютеров, каналов связи и механических механизмов.","Состоит из типов компьютеров, их устройств и панелей управления.","Состоит из различных типов компьютеров, сетевых информационных компонентов и электрооборудования."]},
{q:"Протоколы, не являющиеся сетевыми протоколами:",o:["HTML","TCP/IP","СОСКАЛЬЗЫВАТЬ","ФТП","ППП"]},
{q:"Сколько слоев имеет модель OSI?",o:["Уровень 7","Уровень 8","Уровень 9","Уровень 6","Уровень 5"]},
{q:"Пятый слой модели OSI называется...",o:["сессионный","применяемый","транспорт","онлайн","канал"]},
{q:"Первый слой модели OSI называется...",o:["физический","сессионный","канал","транспорт","онлайн"]},
{q:"Общий объем информации, передаваемой через один сетевой компьютер в интернете, называется...",o:["трафик","расписание","транзит","фонд","количество"]},
{q:"Мы называем это налаживанием связей...",o:["Три слоя модели OSI","Слой 2 модели OSI","4 слоя модели OSI","6 слоев модели OSI","5 слоев модели OSI"]},
{q:"Мы говорим о практичности...",o:["7 слоев модели OSI","4 слоя модели OSI","6 слоев модели OSI","5 слоев модели OSI","Слой 0 модели OSI"]},
{q:"Интернет-провайдер",o:["поставщик","поставщик","исполнитель","дилер","продавец"]},
{q:"Коммутатор компьютера в сети называется...",o:["Центр","Хаб","Хозяин","ICQ","ВАН"]},
{q:"Единица измерения скорости передачи данных через модем:",o:["тело","вши","фасоль","баннер","Бонар"]},
{q:"Устройство для подключения компьютеров к сети через телефонный канал называется...",o:["модем","сканер","порт","слот","сервер"]},
{q:"Язык разметки гипертекста называется...",o:["HTML","JavaScript","Турбо Паскаль","Дельфы","C++"]},
{q:"Что такое веб-страница (HTML-документ)?",o:["текстовый файл типа htm или htm","графический файл типа gif или jpg","текстовый файл типа txt или doc","Двоичный файл типа Com или exe","текстовый файл типа g или txt"]},
{q:"Укажите протокол, реализующий адресацию пакетов в сети...",o:["IP","TCP","DNS","URL","НКП/ ИП"]},
{q:"Какова функция протокола TCP?",o:["выполняет задачу отправки данных.","объединяет информацию в единую систему","разделяет данные на несколько частей","собирает данные","обрабатывает и организует данные"]},
{q:"Информационная составляющая сети…",o:["состоит из типов компьютеров, их устройств и электрических механизмов.","Состоит из типов компьютеров, их устройств, каналов связи и механизмов связи.","состоит из типов компьютеров, каналов связи и механических механизмов.","Состоит из типов компьютеров, их устройств и панелей управления.","Состоит из различных типов компьютеров, сетевых информационных компонентов и электрооборудования."]},
{q:"Какой из телефонных каналов удобнее для связи с поставщиком услуг?",o:["цифровой телефонный канал","Телефонный канал с дополнительным устройством AVU","аналоговый телефонный канал","телефонный канал с блокировщиком","радиотелефонный канал"]},
{q:"С какого символа начинаются и заканчиваются все теги?",o:["Все теги начинаются с символа «меньше» (&lt;) и заканчиваются символом «больше» (&gt;).","Все теги начинаются с символа «открывающей кавычки» (\") и заканчиваются символом «закрывающей кавычки» (\").","Все теги начинаются со знака плюс (+) и заканчиваются знаком минус (-).","все тег \"звезда\" (*) символ начинается, и \"точно по делу\" с символом (.) конец","Все теги начинаются с восклицательного знака (!) и заканчиваются вопросительным знаком (?)."]},
{q:"Какой атрибут достаточно использовать для тега &lt;FONT&gt;, чтобы изменить цвет шрифта?",o:["Чтобы изменить цвет шрифта, просто используйте атрибут COLOR-=\"X\" в теге &lt;FONT&gt;.","Чтобы изменить цвет шрифта, просто используйте атрибут COLOR-=\"V\" в теге &lt;TXT&gt;.","Чтобы изменить цвет шрифта, просто добавьте атрибут COLOR-=\"C\" к тегу &lt;BAS&gt;.","Чтобы изменить цвет шрифта, просто используйте атрибут COLOR-=\"E\" в теге &lt;DOC&gt;.","Чтобы изменить цвет шрифта, просто добавьте атрибут COLOR-=\"F\" к тегу &lt;COM&gt;."]},
{q:"Элемент, образующий строку таблицы:",o:["ТР","HR","ТД","БР","ТХ"]},
{q:"Элемент ячейки, представляющий собой имя столбца или строки в таблице:",o:["ТХ","ТД","ТР","HR","БР"]},
{q:"Какой тег используется для представления обычных ячеек:",o:["ТД","ТХ","HR","БР","ТР"]},
{q:"Какой атрибут следует использовать для объединения ячеек столбца:",o:["колспан","расстояние между клетками","строка span","клеточная закладка","правила"]},
{q:"Какой атрибут следует использовать для объединения ячеек строки:",o:["строка span","расстояние между клетками","колспан","правила","клеточная закладка"]},
{q:"Какой атрибут используется для указания количества пустого пространства в ячейках, окружающих данные?",o:["клеточная закладка","расстояние между клетками","фон","колспан","выше"]},
{q:"Какой атрибут типа double используется для изменения цвета заданного текста?",o:["ЦВЕТ ШРИФТА","BGCOLOR","ЦВЕТ ТЕКСТА","ШРИФТ","РАЗМЕР ШРИФТА"]},
{q:"Какие значения принимает атрибут ALIGN?",o:["левый, центр, правый, обосновать","ширина, высота, свет, выравнивание","свет, центр, справа, обосновать","верх, середина, выравнивание, низ","левый, средний, обосновать, правый"]},
{q:"Какой атрибут используется для вставки изображения в документ?",o:["IMG","КАК ДЕЛА","ВСТРОЕННЫЙ","ФОН","ПОД"]},
{q:"Какой атрибут определяет структуру фреймов?",o:["НАБОР РАМОК","IFRAME","РАМКА","NOFRAMES","ВСТРОЕННЫЙ"]},
{q:"Какой атрибут используется для установки информации во фреймах:",o:["РАМКА","IFRAME","НАБОР РАМОК","ВСТРОЕННЫЙ","NOFRAMES"]},
{q:"Какой атрибут мы используем для работы с музыкальными файлами:",o:["ВСТРОЕННЫЙ","IMG","СКР","КАК ДЕЛА","ПОД"]},
{q:"Атрибут, указывающий на файл, который необходимо загрузить:",o:["СКР","КАК ДЕЛА","IMG","ПОД","ВСТРОЕННЫЙ"]},
{q:"Элемент, из которого состоит направляющая:",o:["МАРКЕТ","ВСТРОЕННЫЙ","ВЫСОТА МАРГИНХАЙТ","НАБОР РАМОК","IMG"]},
{q:"Атрибут, указывающий, сколько раз ползунок проходит по экрану:",o:["Петля","Поведение","Scrollamount","Направление","Scrolldelay"]},
{q:"Какой атрибут используется для обозначения скорости движения:",o:["Scrollamount","Направление","Scrolldelay","Петля","Поведение"]},
{q:"Атрибут, управляющий полосой прокрутки в пределах определенной области:",o:["Прокрутка","Scrollamount","Поведение","Направление","Scrolldelay"]},
{q:"Параметры атрибута SCROLING:",o:["да, нет, авто","слева, в центре, справа","левый, средний, правый","верх, центр, низ","выравнивание, верх, низ"]},
{q:"Устройство, организующее диалог с пользователем на веб-странице:",o:["форма","рамка","скользящая направляющая","стол","связь"]},
{q:"С какого двойного тега начинается шаблон?",o:["Форма и /Форма","Frame и /Frame","iframe и /Iframe","Frameset и /Framese","Таблица и /Таблица"]},
{q:"Какой атрибут используется для указания шрифта?",o:["ШРИФТ","ЦВЕТ ТЕКСТА","ЦВЕТ ШРИФТА","РАЗМЕР ШРИФТА","BGCOLOR"]},
{q:"Команда для создания элемента управления выглядит следующим образом:",o:["ВХОД","ЦЕНИТЬ","ТИП","КНОПКА","ИМЯ"]},
{q:"Параметр, определяющий элемент управления:",o:["ТИП","ВХОД","ЦЕНИТЬ","КНОПКА","ИМЯ"]},
{q:"Параметр, определяющий текст, отображаемый в элементе управления:",o:["ЦЕНИТЬ","ИМЯ","ТИП","ВХОД","КНОПКА"]},
{q:"Окно для ввода текста в одну строку:",o:["TYPE=text","TYPE=radio","TYPE=checkbox","TYPE=hidden","TYPE=password"]},
{q:"Окно для ввода ключа:",o:["TYPE=password","TYPE=checkbox","TYPE=text","TYPE=radio","TYPE=hidden"]},
{q:"Текстовое окно:",o:["Текстовое поле","Вариант","Ценить","Скрытый","Выбирать"]},
{q:"Переключатель:",o:["TYPE=radio","TYPE=checkbox","TYPE=hidden","TYPE=reset","TYPE=text"]},
{q:"Отмеченный прямоугольник:",o:["TYPE=checkbox","TYPE=password","TYPE=text","TYPE=hidden","TYPE=radio"]},
{q:"Удалить кнопку:",o:["TYPE=reset","TYPE=radio","TYPE=password","TYPE=text","TYPE=hidden"]},
{q:"Для создания кнопки используется следующий элемент:",o:["КНОПКА","ВАРИАНТ","ВЫБИРАТЬ","ВХОД","Текстовая область"]},
{q:"Атрибут, определяющий размер и состав кадров на экране:",o:["НАБОР РАМОК","IFRAME","РАМКА","ФОРМА","NOFRAMES"]},
{q:"Атрибут, определяющий HTML-файл для каждого фрейма, выглядит следующим образом:",o:["РАМКА","НАБОР РАМОК","IFRAME","NOFRAMES","ФОРМА"]},
{q:"Атрибут, не позволяющий перемещать границы фреймов с помощью мыши:",o:["Изменение размера недоступно","Ширина поля","Без рамок","Высота поля","Прокрутка"]},
{q:"Что такое знак?",o:["Указывает точку в этом документе, к которой следует перейти по ссылке.","Указывает на наличие одной запятой в данном документе, которая чередуется с другой буквой.","Указывает место в этом документе, которое перемещается по номеру.","Указывает один цвет в этом документе, который будет чередоваться с другими цветами.","Этот документ, представляющий собой последовательность изображений, раскрывает скрытую в них красоту."]},
{q:"Объяснение форматов &lt;Р ALIGN=« left» x/ P&gt;, используемых в форматировании HTML-страниц...",o:["выравнивание автомагистралей","сглаживание прямых дорог","сглаживание гладких дорог","выравнивание обработанных дорог","сглаживание изогнутых дорог"]},
{q:"Объяснение формата &lt;FONT FACE=*&gt;&lt;/FONT&gt;, используемого в HTML...",o:["список шрифтов","список каталога","список бумаг","список дисков","список файлов"]},
{q:"Объяснение формата &lt;А HREF=\"URL\"&gt; TEKCT&lt;/А&gt; для вставки гиперссылок, используемых в HTML...",o:["ссылка на другую страницу","ссылка на другой диск","ссылка на другой файл","ссылка на эту страницу","ссылка на другой каталог"]},
{q:"В HTML используется понятие URL — унифицированный указатель ресурса...",o:["универсальный указатель ресурса (веб-адрес)","универсальный графический указатель (адрес документа в каталоге)","универсальный указатель темы (адрес документа в файловой сети)","Универсальный указатель документа (адрес документа в сети в программе)","Универсальный музыкальный локатор (адрес документа в интернете для музыкальных произведений)"]},
{q:"&lt;HR&gt;",o:["Этот символ обозначает горизонтальную линию.","Начало и конец окна браузера в HTML-разметке","Этот атрибут определяет толщину линии.","Этот символ используется для перехода на новую строку без разрыва абзаца.","Теперь это будет определяться шириной экрана."]},
{q:"Протоколы сетевого уровня...",o:["Она создается в виде программного модуля и выполняется в сети, называемой хостом, и на компьютере, называемом шлюзом, расположенном посередине.","протокол управления сообщениями","Протокол передачи дейтаграмм. Этот протокол предоставляет услуги маршрутизации.","дополнительный протокол, решающий проблему маршрутизации на коротких путях","Определяет адреса машин, используя обратный протокол ARP."]},
{q:"RARP – Протокол обратного разрешения адресов – Протокол маршрутизации...",o:["Определяет адреса машин, используя обратный протокол ARP.","Она создается в виде программного модуля и выполняется в сети, называемой хостом, и на компьютере, называемом шлюзом, расположенном посередине.","протокол управления сообщениями","Протокол передачи дейтаграмм. Этот протокол предоставляет услуги маршрутизации.","дополнительный протокол, решающий проблему маршрутизации на коротких путях"]},
{q:"NIS – Network Information Service – дополнительный протокол обслуживания...",o:["хранит информацию о клиентах в интернете.","отправляет информацию о маршрутизации во внутренние сети","Позволяет получать доступ к файлам на удаленном компьютере так, как если бы они находились на локальном компьютере.","передает информацию о маршрутизации между шлюзами.","отправляет информацию о маршрутизации во внешние сети"]},
{q:"Как называется сетевая система, которая позволяет любому компьютеру обмениваться и передавать информацию по всему миру?",o:["Интернет","Сеть","Сервер","Протокол","Мессенджер"]},
{q:"Как называется особый способ соединения компьютеров друг с другом в локальной сети?",o:["Клиент-сервер","Сервер","Интернет-сеть","Протокол","Платеж"]},
{q:"протокол передачи файлов",o:["ФТП",".PTP","LDAP","TCP/IP","VPN"]},
{q:"Какие тексты можно читать на компьютере или другом электронном устройстве?",o:["Гипертекст","Гипермедиа","Гиперссылка","Тексты","Файл"]},
{q:"Ученый, изобретший HTML",o:["Тим Бернерс-Ли","Андрис ван Дам","Тед Нельсон","Тим –Бриттани-Ли","Марко ван Бастен"]},
{q:"Ниже перечислены нестандартные теги:",o:["&lt;hr&gt;, &lt;img&gt;","&lt;html&gt;&lt;/html&gt;,","&lt;hl&gt;&lt;/hl&gt;","&lt;p&gt;&lt;/p&gt;","&lt;https&gt;&lt;/https&gt;"]},
{q:"Какой тег используется для создания заголовка строки заголовка?",o:["&lt;title&gt;&lt;/title&gt;","&lt;body&gt;&lt;/body&gt;","&lt;html&gt;&lt;/html&gt;","&lt;big&gt; &lt;/big&gt;","&lt;name&gt;&lt;/name&gt;"]},
{q:"Какой тег используется для выделения текста жирным шрифтом?",o:["&lt;B&gt;","&lt;I&gt;","&lt;U&gt;","&lt;P&gt;","&lt;S&gt;"]},
{q:"Какой термин ввёл в обиход Тед Нельсон в 1963 году?",o:["Гипертекст","Дескриптор","Ярлык","HTML","Сервер"]},
{q:"Основной текст располагается в теле документа между тегами ........... Замените многоточие соответствующим словом.",o:["&lt;head&gt;&lt;/head&gt;","&lt;html&gt;&lt;/html&gt;","&lt;title&gt;&lt;/title&gt;","&lt;body&gt;&lt;/body&gt;","&lt;air&gt; &lt;/air&gt;"]},
{q:"Какова функция тега &lt;BR&gt;?",o:["Оставьте пустую строку","Кнопка","Выделить текст","Создание рамки","тимбилдинг"]},
{q:"Какой тег используется для установки размера шрифта, превышающего базовый размер шрифта?",o:["&lt;БОЛЬШОЙ&gt;","&lt;BR&gt;","&lt;Подпись&gt;","&lt;HR&gt;","&lt;FR&gt;"]},
{q:"Укажите тег, используемый для разделения текста на абзацы.",o:["&lt;P&gt;&lt;/P&gt;","&lt;H1&gt;","&lt;BR&gt;","&lt;U&gt;","&lt;R&gt;"]},
{q:"Что реализует список в &lt;UL&gt;?",o:["Маркированный список","Пронумерованный список","Список определений","Правильный ответ не показан.","Запланированный список"]},
{q:"Web – Название тега, используемого для создания таблицы в документе.",o:["&lt;таблица&gt;","&lt;Подпись&gt;","&lt;РАМКА&gt;","&lt;ШРИФТ&gt;","&lt;правая&gt;"]},
{q:"Отображение HTML-документов одновременно на странице браузера.",o:["Рамки","Формы","веб-страница","Списки","Серверы"]},
{q:"Укажите атрибут, определяющий количество вертикальных кадров.",o:["столбцы","ряды","цвет","выровнять","основной"]},
{q:"Какова функция атрибута Rows?",o:["Возвращает количество горизонтальных кадров.","Возвращает количество вертикальных кадров.","Возвращает количество горизонтальных фигур","Указывает количество вертикальных фигур","Восстанавливает формы"]},
{q:"Как ещё можно назвать этот тег?",o:["Дескриптор","Код","Веб-тег","Дизайнер","Верхний/нижний колонтитул"]},
{q:"Покажите синтаксис для записи поля пароля.",o:["&lt;input type=\"text\" name \"password\"/&gt;","&lt;input type=\"text\" name \"firstname\"/&gt;","&lt;input type=\"text\" name \"user\"/&gt;","&lt;input type=\"text\" name \"lastname\"/&gt;","&lt;input type=\"text\" name \"person\"/&gt;"]},
{q:"Что такое TCP/IP?",o:["Протокол, контролирующий прием/передачу информации.","программа сортировки информации","сеть хранения информации","Интернет-адрес","Антивирус"]},
{q:"Из скольких частей (чисел) состоит IP-адрес?",o:["4 части (числа), разделённые точкой.","5 чисел, разделённых дефисом.","Из 10 чисел в последовательности","2 цифры","Из 4 сложенных цифр"]},
{q:"Что такое браузер?",o:["Программа на компьютере","Антивирус","Уборщик","Интернет","БАРАН"]},
{q:"Основная функция браузерной программы:",o:["Откройте веб-страницу по введенному адресу.","Управление компьютером","Изобретение новых идей","Скрыть IP-адрес","Написание веб-ссылок"]},
{q:"Какой код используется для отправки электронных писем пользователю в компьютерной сети?",o:["Двоичный","Шестнадцатеричная система счисления","Графический подход","Цифровой","Символический"]},
{q:"Символ, разделяющий две части адреса электронной почты.",o:["@","!","*","Нет.",":"]},
{q:"Из чего состоит адрес почтового сервера?",o:["Из доменов","Из чисел","Из символов","Из писем","Из ничего"]},
{q:"Какой символ разделяет части адреса почтового сервера?",o:[":","*","!","@","Нет."]},
{q:"Что такое FTP?",o:["протокол передачи файлов","программа защиты файлов","Как создать программу","Программа вывода гипертекста","Программа для чтения гипертекста"]},
{q:"Популярные российские поисковые системы:",o:["Рамблер, Яндекс, Апорт","Google, Firefox","Microsoft Edge, Google, Яндекс","Бинг, Яху!","Яндекс, Google, Нигма"]},
{q:"Что такое веб-страница?",o:["Электронный документ в системе WWW","Веб-сайт написан на языке HTTPS.","Документ, расположенный в гипертекстовой системе.","Документ написан в формате HTML.","Документ хранится на жестком диске."]},
{q:"Интернет — это...",o:["крупномасштабная всемирная сеть","локальная сеть","региональная информационно-компьютерная сеть","локальная информационная сеть","корпоративная сеть"]},
{q:"В каком году появился интернет?",o:["1983","1993","1985","1982","1987"]},
{q:"Основные ячейки интернет-сети:",o:["локальная сеть","хост-компьютеры","Волоконно-оптические кабели с очень высокой проводимостью","телефонные линии","телефонные линии"]},
{q:"Стандартный интерфейс CGI выглядит следующим образом:",o:["Реализует серверные приложения, вызываемые по URL-адресу.","Волоконно-оптические кабели с очень высокой проводимостью","состоит из типов компьютеров, каналов связи и механических механизмов.","Состоит из типов компьютеров, их устройств и панелей управления.","Состоит из различных типов компьютеров, сетевых информационных компонентов и электрооборудования."]},
{q:"Протоколы, не являющиеся сетевыми протоколами:",o:["HTML","TCP/IP","СОСКАЛЬЗЫВАТЬ","ФТП","ППП"]},
{q:"Сколько слоев имеет модель OSI?",o:["Уровень 7","Уровень 8","Уровень 9","Уровень 6","Уровень 5"]},
{q:"Пятый слой модели OSI называется...",o:["сессионный","применяемый","транспорт","онлайн","канал"]},
{q:"Первый слой модели OSI называется...",o:["физический","сессионный","канал","транспорт","онлайн"]},
{q:"Общий объем информации, передаваемой через один сетевой компьютер в интернете, называется...",o:["трафик","расписание","транзит","фонд","количество"]},
{q:"Мы называем это налаживанием связей...",o:["Три слоя модели OSI","Слой 2 модели OSI","4 слоя модели OSI","6 слоев модели OSI","5 слоев модели OSI"]},
{q:"Мы говорим о практичности...",o:["7 слоев модели OSI","4 слоя модели OSI","6 слоев модели OSI","5 слоев модели OSI","Слой 0 модели OSI"]},
{q:"Интернет-провайдер",o:["поставщик","поставщик","исполнитель","дилер","продавец"]},
{q:"Коммутатор компьютера в сети называется...",o:["Центр","Хаб","Хозяин","ICQ","ВАН"]},
{q:"Единица измерения скорости передачи данных через модем:",o:["тело","вши","фасоль","баннер","Бонар"]},
{q:"Устройство для подключения компьютеров к сети через телефонный канал называется...",o:["модем","сканер","порт","слот","сервер"]},
{q:"Язык разметки гипертекста называется...",o:["HTML","JavaScript","Турбо Паскаль","Дельфы","C++"]},
{q:"Что такое веб-страница (HTML-документ)?",o:["текстовый файл типа htm или htm","графический файл типа gif или jpg","текстовый файл типа txt или doc","Двоичный файл типа Com или exe","текстовый файл типа g или txt"]},
{q:"Укажите протокол, реализующий адресацию пакетов в сети...",o:["IP","TCP","DNS","URL","НКП/ ИП"]},
{q:"Какова функция протокола TCP?",o:["выполняет задачу отправки данных.","объединяет информацию в единую систему","разделяет данные на несколько частей","собирает данные","обрабатывает и организует данные"]},
{q:"Информационная составляющая сети…",o:["состоит из типов компьютеров, их устройств и электрических механизмов.","Состоит из типов компьютеров, их устройств, каналов связи и механизмов связи.","состоит из типов компьютеров, каналов связи и механических механизмов.","Состоит из типов компьютеров, их устройств и панелей управления.","Состоит из различных типов компьютеров, сетевых информационных компонентов и электрооборудования."]},
{q:"Какой из телефонных каналов удобнее для связи с поставщиком услуг?",o:["цифровой телефонный канал","Телефонный канал с дополнительным устройством AVU","аналоговый телефонный канал","телефонный канал с блокировщиком","радиотелефонный канал"]},
{q:"С какого символа начинаются и заканчиваются все теги?",o:["Все теги начинаются с символа «меньше» (&lt;) и заканчиваются символом «больше» (&gt;).","Все теги начинаются с символа «открывающей кавычки» (\") и заканчиваются символом «закрывающей кавычки» (\").","Все теги начинаются со знака плюс (+) и заканчиваются знаком минус (-).","все тег \"звезда\" (*) символ начинается, и \"точно по делу\" с символом (.) конец","Все теги начинаются с восклицательного знака (!) и заканчиваются вопросительным знаком (?)."]},
{q:"Какой атрибут достаточно использовать для тега &lt;FONT&gt;, чтобы изменить цвет шрифта?",o:["Чтобы изменить цвет шрифта, просто используйте атрибут COLOR-=\"X\" в теге &lt;FONT&gt;.","Чтобы изменить цвет шрифта, просто используйте атрибут COLOR-=\"V\" в теге &lt;TXT&gt;.","Чтобы изменить цвет шрифта, просто добавьте атрибут COLOR-=\"C\" к тегу &lt;BAS&gt;.","Чтобы изменить цвет шрифта, просто используйте атрибут COLOR-=\"E\" в теге &lt;DOC&gt;.","Чтобы изменить цвет шрифта, просто добавьте атрибут COLOR-=\"F\" к тегу &lt;COM&gt;."]},
{q:"Элемент, образующий строку таблицы:",o:["ТР","HR","ТД","БР","ТХ"]},
{q:"Элемент ячейки, представляющий собой имя столбца или строки в таблице:",o:["ТХ","ТД","ТР","HR","БР"]},
{q:"Какой тег используется для представления обычных ячеек:",o:["ТД","ТХ","HR","БР","ТР"]},
{q:"Какой атрибут следует использовать для объединения ячеек столбца:",o:["колспан","расстояние между клетками","строка span","клеточная закладка","правила"]},
{q:"Какой атрибут следует использовать для объединения ячеек строки:",o:["строка span","расстояние между клетками","колспан","правила","клеточная закладка"]},
{q:"Какой атрибут используется для указания количества пустого пространства в ячейках, окружающих данные?",o:["клеточная закладка","расстояние между клетками","фон","колспан","выше"]},
{q:"Какой атрибут типа double используется для изменения цвета заданного текста?",o:["ЦВЕТ ШРИФТА","BGCOLOR","ЦВЕТ ТЕКСТА","ШРИФТ","РАЗМЕР ШРИФТА"]},
{q:"Какие значения принимает атрибут ALIGN?",o:["левый, центр, правый, обосновать","ширина, высота, свет, выравнивание","свет, центр, справа, обосновать","верх, середина, выравнивание, низ","левый, средний, обосновать, правый"]},
{q:"Какой атрибут используется для вставки изображения в документ?",o:["IMG","КАК ДЕЛА","ВСТРОЕННЫЙ","ФОН","ПОД"]},
{q:"Какой атрибут определяет структуру фреймов?",o:["НАБОР РАМОК","IFRAME","РАМКА","NOFRAMES","ВСТРОЕННЫЙ"]},
{q:"Какой атрибут используется для установки информации во фреймах:",o:["РАМКА","IFRAME","НАБОР РАМОК","ВСТРОЕННЫЙ","NOFRAMES"]},
{q:"Какой атрибут мы используем для работы с музыкальными файлами:",o:["ВСТРОЕННЫЙ","IMG","СКР","КАК ДЕЛА","ПОД"]},
{q:"Атрибут, указывающий на файл, который необходимо загрузить:",o:["СКР","КАК ДЕЛА","IMG","ПОД","ВСТРОЕННЫЙ"]},
{q:"Элемент, из которого состоит направляющая:",o:["МАРКЕТ","ВСТРОЕННЫЙ","ВЫСОТА МАРГИНХАЙТ","НАБОР РАМОК","IMG"]},
{q:"Атрибут, указывающий, сколько раз ползунок проходит по экрану:",o:["Петля","Поведение","Scrollamount","Направление","Scrolldelay"]},
{q:"Какой атрибут используется для обозначения скорости движения:",o:["Scrollamount","Направление","Scrolldelay","Петля","Поведение"]},
{q:"Атрибут, управляющий полосой прокрутки в пределах определенной области:",o:["Прокрутка","Scrollamount","Поведение","Направление","Scrolldelay"]},
{q:"Параметры атрибута SCROLING:",o:["да, нет, авто","слева, в центре, справа","левый, средний, правый","верх, центр, низ","выравнивание, верх, низ"]},
{q:"Устройство, организующее диалог с пользователем на веб-странице:",o:["форма","рамка","скользящая направляющая","стол","связь"]},
{q:"С какого двойного тега начинается шаблон?",o:["Форма и /Форма","Frame и /Frame","iframe и /Iframe","Frameset и /Framese","Таблица и /Таблица"]},
{q:"Какой атрибут используется для указания шрифта?",o:["ШРИФТ","ЦВЕТ ТЕКСТА","ЦВЕТ ШРИФТА","РАЗМЕР ШРИФТА","BGCOLOR"]},
{q:"Команда для создания элемента управления выглядит следующим образом:",o:["ВХОД","ЦЕНИТЬ","ТИП","КНОПКА","ИМЯ"]},
{q:"Какой тег используется для представления обычных ячеек:",o:["ТД","ТХ","HR","БР","ТР"]},
{q:"Какой атрибут следует использовать для объединения ячеек столбца:",o:["колспан","расстояние между клетками","строка span","клеточная закладка","правила"]},
{q:"Какой атрибут следует использовать для объединения ячеек строки:",o:["строка span","расстояние между клетками","колспан","правила","клеточная закладка"]},
{q:"Какой атрибут используется для указания количества пустого пространства в ячейках, окружающих данные?",o:["клеточная закладка","расстояние между клетками","фон","колспан","выше"]},
{q:"Какой атрибут типа double используется для изменения цвета заданного текста?",o:["ЦВЕТ ШРИФТА","BGCOLOR","ЦВЕТ ТЕКСТА","ШРИФТ","РАЗМЕР ШРИФТА"]},
{q:"Какие значения принимает атрибут ALIGN?",o:["левый, центр, правый, обосновать","ширина, высота, свет, выравнивание","свет, центр, справа, обосновать","верх, середина, выравнивание, низ","левый, средний, обосновать, правый"]},
{q:"Какой атрибут используется для вставки изображения в документ?",o:["IMG","КАК ДЕЛА","ВСТРОЕННЫЙ","ФОН","ПОД"]},
{q:"Элемент, образующий строку таблицы:",o:["ТР","HR","ТД","БР","ТХ"]},
{q:"Элемент ячейки, представляющий собой имя столбца или строки в таблице:",o:["ТХ","ТД","ТР","HR","БР"]},
{q:"Какой тег используется для представления обычных ячеек:",o:["ТД","ТХ","HR","БР","ТР"]},
{q:"Какой атрибут следует использовать для объединения ячеек столбца:",o:["колспан","расстояние между клетками","строка span","клеточная закладка","правила"]},
{q:"Какой атрибут следует использовать для объединения ячеек строки:",o:["строка span","расстояние между клетками","колспан","правила","клеточная закладка"]},
{q:"Какой атрибут используется для указания количества пустого пространства в ячейках, окружающих данные?",o:["клеточная закладка","расстояние между клетками","фон","колспан","выше"]},
{q:"Какой атрибут типа double используется для изменения цвета заданного текста?",o:["ЦВЕТ ШРИФТА","BGCOLOR","ЦВЕТ ТЕКСТА","ШРИФТ","РАЗМЕР ШРИФТА"]},
{q:"Какие значения принимает атрибут ALIGN?",o:["левый, центр, правый, обосновать","ширина, высота, свет, выравнивание","свет, центр, справа, обосновать","верх, середина, выравнивание, низ","левый, средний, обосновать, правый"]},
{q:"Какой атрибут используется для вставки изображения в документ?",o:["IMG","КАК ДЕЛА","ВСТРОЕННЫЙ","ФОН","ПОД"]},
{q:"Какой атрибут определяет структуру фреймов?",o:["НАБОР РАМОК","IFRAME","РАМКА","NOFRAMES","ВСТРОЕННЫЙ"]},
{q:"HTML (язык гипертекстовой разметки) — это...",o:["конструктор веб-страниц","язык программирования","просмотрщик веб-страниц","Интернет-сервер","Инструмент для создания веб-страниц"]},
{q:"Гипертекст — это...",o:["Текст, сочетающий в себе оформление, графику, видео- или аудиоинформацию.","очень большой текст","текст, набранный на компьютере","текст, набранный крупным шрифтом","страница с текстом и изображениями"]},
{q:"Что такое фамилия?",o:["Команды разметки исходного текста HTML","Операторы, используемые в HTML","HTML-команды, которые создают ссылки на исходный текст.","Строки, используемые в HTML","Команды, которые создают ссылки на конец текста в HTML."]},
{q:"Какие символы открывают и закрывают фамилию?",o:["&lt;;&gt;","(;)","/;/","{;}","[;]"]},
{q:"Для чего используется тег &lt;HEAD&gt; ..... &lt;/HEAD&gt;?",o:["тематическая часть документа, то есть содержащая информацию о документе в целом.","создать документ","создать титульную страницу документа","изменить название общего документа","назвать документ"]},
{q:"Для чего используется тег &lt;TITLE&gt;.....&lt;/TITLE&gt;?",o:["дать документу его официальное название","написать заголовок общего документа","создать основной текст документа для последующего написания.","создать документ","создать титульную страницу документа"]},
{q:"Для чего используется кожа?",o:["создать текст документа, который будет отображаться на экране.","назвать документ","написать заголовок общего документа","увидеть текст, который нужно написать","выдать документ"]},
{q:"Какие теги используются для создания подзаголовков в HTML-документах?",o:["Начинается с тегов &lt;H1&gt; и &lt;/H1&gt; и продолжается до тегов &lt;H6&gt; и &lt;/H6&gt;.","Начинается всё с тегов &lt;H1&gt; и &lt;/H1&gt;.","Он создается, начиная с тегов &lt;Н6&gt; и &lt;/Н6&gt;.","Сколько бы тегов вы ни использовали, вы всё равно это поймёте.","Начинается с тегов &lt;H1&gt; и &lt;/H1&gt; и продолжается до тегов &lt;H2&gt; и &lt;/H2&gt;."]},
{q:"Какие функциональные части содержатся в HTML-документах?",o:["заголовки и абзацы","тексты","темы","абзацы","тексты и темы"]},
{q:"Для чего используются теги &lt;CAPTION&gt; и &lt;/CAPTION&gt;?",o:["дать таблице название","написать заголовок общего документа","дать документу его официальное название","создать текст документа, который будет отображаться на экране.","создать титульную страницу документа"]}
];

const L=["А","Б","С","Д","Е"];
const TOTAL=20,TL=40*60;
var qs=[],ans=[],cur=0,tid=null,tl=TL,done=false;

function shuffle(a){return a.slice().sort(function(){return Math.random()-0.5;})}

function startQuiz(){
  var pool=shuffle(ALL_Q).slice(0,TOTAL);
  qs=pool.map(function(q){
    var sh=shuffle([0,1,2,3,4]);
    return{q:q.q,o:sh.map(function(i){return q.o[i];}),a:sh.indexOf(0)};
  });
  ans=[];for(var i=0;i<TOTAL;i++)ans.push(null);
  cur=0;tl=TL;done=false;
  show("quiz-screen");
  render();
  startTimer();
}

function startTimer(){
  clearInterval(tid);
  tid=setInterval(function(){
    tl--;
    var m=Math.floor(tl/60),s=tl%60;
    var el=document.getElementById("tval");
    var box=document.getElementById("timer");
    if(el)el.textContent=(m<10?"0":"")+m+":"+(s<10?"0":"")+s;
    if(box){
      box.className="timer";
      if(tl<=300)box.classList.add("danger");
      else if(tl<=600)box.classList.add("warn");
    }
    if(tl<=0){clearInterval(tid);document.getElementById("tovl").classList.add("show");}
  },1000);
}

function render(){
  var q=qs[cur],ua=ans[cur];
  var html='<div class="qcard"><div class="qlabel">Вопрос '+(cur+1)+' из '+TOTAL+'</div><div class="qtext">'+q.q+'</div><div class="opts">';
  for(var i=0;i<q.o.length;i++){
    var sel=(ua===i)?' sel':'';
    html+='<div class="opt'+sel+'" onclick="pick('+i+')"><span class="ol">'+L[i]+'</span><span class="ot">'+q.o[i]+'</span></div>';
  }
  html+='</div></div>';
  document.getElementById("qwrap").innerHTML=html;
  document.getElementById("qbody").scrollTop=0;
  document.getElementById("qcnt").textContent=(cur+1)+" / "+TOTAL;
  document.getElementById("pfill").style.width=Math.round((cur+1)/TOTAL*100)+"%";
  document.getElementById("bbk").style.visibility=cur===0?"hidden":"visible";
  var nb=document.getElementById("bnxt");
  if(cur===TOTAL-1){nb.textContent="Завершить ✓";nb.className="btn-nxt finish";}
  else{nb.textContent="Следующий →";nb.className="btn-nxt";}
}

function pick(oi){
  if(done)return;
  ans[cur]=oi;
  var opts=document.querySelectorAll(".opt");
  for(var i=0;i<opts.length;i++)opts[i].className="opt"+(i===oi?" sel":"");
}

function goNext(){
  if(cur<TOTAL-1){cur++;render();return;}
  var answered=0;for(var i=0;i<ans.length;i++)if(ans[i]!==null)answered++;
  if(answered<TOTAL){
    document.getElementById("modal-msg").textContent="Вы ответили на "+answered+" из "+TOTAL+" вопросов. Всё равно завершить?";
    document.getElementById("modal").classList.add("show");
  }else{finish();}
}

function confirmFinish(){closeModal();finish();}
function closeModal(){document.getElementById("modal").classList.remove("show");}
function goPrev(){if(cur>0){cur--;render();}}
function dismissTimeout(){document.getElementById("tovl").classList.remove("show");finish();}

function finish(){
  done=true;clearInterval(tid);
  var score=0;for(var i=0;i<TOTAL;i++)if(ans[i]===qs[i].a)score++;
  var skip=0;for(var i=0;i<TOTAL;i++)if(ans[i]===null)skip++;
  var wrong=TOTAL-score-skip;
  var pct=Math.round(score/TOTAL*100);
  var used=TL-tl,mn=Math.floor(used/60),sc=used%60;
  var g=pct>=90?"Отлично!":pct>=70?"Хорошо!":pct>=50?"Удовлетворительно":"Нужно повторить";
  var gc=pct>=90?"excellent":pct>=70?"good":pct>=50?"ok":"fail";
  document.getElementById("rgrade").textContent=g;
  document.getElementById("rgrade").className="rgrade "+gc;
  document.getElementById("rsub").textContent=score+" / "+TOTAL+" правильных — "+pct+"%";
  document.getElementById("sgrid").innerHTML=
    '<div class="sc"><div class="sv g">'+score+'</div><div class="sl">Правильно</div></div>'+
    '<div class="sc"><div class="sv r">'+wrong+'</div><div class="sl">Неверно</div></div>'+
    '<div class="sc"><div class="sv m">'+skip+'</div><div class="sl">Пропущено</div></div>'+
    '<div class="sc"><div class="sv b">'+mn+"м "+(sc<10?"0":"")+sc+"с"+'</div><div class="sl">Затрачено</div></div>';
  var rv="";
  for(var i=0;i<TOTAL;i++){
    var ua=ans[i],ca=qs[i].a,ok=(ua===ca),sk=(ua===null);
    var cc=sk?"skip":ok?"ok":"err";
    var ah=sk?'<div class="rva ask"><span class="rtag">ОТВЕТ</span><span>'+qs[i].o[ca]+'</span></div>':
      ok?'<div class="rva aok"><span class="rtag">✓</span><span>'+qs[i].o[ca]+'</span></div>':
      '<div class="rva aerr"><span class="rtag">✗ ВЫ</span><span>'+qs[i].o[ua]+'</span></div>'+
      '<div class="rva aok"><span class="rtag">✓ ВЕРНО</span><span>'+qs[i].o[ca]+'</span></div>';
    rv+='<div class="rvc '+cc+'"><div class="rvq">'+(i+1)+'. '+qs[i].q+'</div>'+ah+'</div>';
  }
  document.getElementById("rlist").innerHTML=rv;
  show("result-screen");
}

function newQuiz(){show("start-screen");}
function scrollToReview(){document.getElementById("rsep").scrollIntoView({behavior:"smooth"});}
function show(id){
  var ss=document.querySelectorAll(".screen");
  for(var i=0;i<ss.length;i++)ss[i].classList.remove("active");
  document.getElementById(id).classList.add("active");
}
</script>
</body>
</html>
