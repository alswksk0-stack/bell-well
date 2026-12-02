<!doctype html>

<html lang="ko">

<head>

<meta charset="utf-8">

<meta name="viewport" content="width=device-width, initial-scale=1">

<meta name="theme-color" content="#102124">

<title>종을 삼킨 우물 | 텍스트 로그라이크</title>

<style>

  :root {

    color-scheme: dark;

    --bg: #0b171a; --panel: #14282b; --line: #395254;

    --ink: #eff4e9; --muted: #b2c5bd; --gold: #f3d495;

  }

  * { box-sizing: border-box; }

  body {

    margin: 0; min-height: 100vh; color: var(--ink);

    background: radial-gradient(ellipse at top, #244447, var(--bg) 70%);

    font: 16px/1.7 system-ui, sans-serif; word-break: keep-all;

  }

  main { width: min(680px, calc(100% - 32px)); margin: 36px auto; }

  header { border-bottom: 1px solid var(--line); padding-bottom: 15px; }

  small, #place, summary { color: var(--gold); }

  h1, h2 { font-family: Georgia, "Batang", serif; line-height: 1.35; }

  h1 { margin: 4px 0; font-size: clamp(2rem, 8vw, 3.2rem); }

  h2 { margin: 4px 0 12px; }

  #stats { display: flex; flex-wrap: wrap; gap: 6px; margin: 16px 0; }

  #stats span {

    border: 1px solid var(--line); padding: 2px 10px;

    border-radius: 12px; font-size: .9rem;

  }

  article {

    background: var(--panel); padding: clamp(18px, 5vw, 32px);

    border: 1px solid var(--line); border-top: 3px solid var(--gold);

    border-radius: 10px;

  }

  #story { white-space: pre-line; }

  #event:not(:empty) {

    border-left: 3px solid #8fc3ae; padding: 6px 12px;

    background: #20393b; color: #d2e8de;

  }

  #choices { display: grid; gap: 9px; margin-top: 18px; }

  button {

    font: inherit; text-align: left; color: var(--ink);

    border: 1px solid #547273; border-radius: 7px;

    padding: 10px 14px; background: #233c3e; cursor: pointer;

  }

  button:hover:not(:disabled) { border-color: var(--gold); background: #2b4849; }

  :focus-visible { outline: 2px solid var(--gold); outline-offset: 2px; }

  button:disabled { opacity: .5; cursor: not-allowed; }

  footer { display: flex; flex-wrap: wrap; align-items: center; gap: 10px; }

  footer, details { margin-top: 14px; font-size: .9rem; color: var(--muted); }

  summary { cursor: pointer; }

  @media (max-width: 480px) { main { margin: 16px auto; } }

</style>

</head>

<body>

<main>

  <header>

    <small>우물 탐사록 · 텍스트 로그라이크</small>

    <h1>종을 삼킨 우물</h1>

    <div>지하 3층에서 종의 혀를 꺼내 살아 돌아오세요.</div>

  </header>

  <div id="stats" aria-label="탐험 상태"></div>

  <article>

    <div aria-live="polite" aria-atomic="true">

      <small id="place"></small>

      <h2 id="title"></h2>

      <p id="event"></p>

      <p id="story"></p>

    </div>

    <div id="choices" aria-label="행동 선택"></div>

    <noscript>게임을 플레이하려면 브라우저의 자바스크립트를 켜 주세요.</noscript>

  </article>

  <footer>

    <button id="drink" type="button">약 마시기 (+3)</button>

    <span>선택: 숫자 1~3 · 약 마시기: H</span>

  </footer>

  <details><summary>이번 탐험 기록</summary><ol id="log"></ol></details>

</main>

<script>

"use strict";

const byId = id => document.getElementById(id);

const pick = n => Math.floor(Math.random() * n);

const choice = (label, run, enabled = true) => ({ label, run, enabled });

let g, current;

function shuffle(list) {

  const a = list.slice();

  for (let i = a.length - 1; i > 0; i--) {

    const j = pick(i + 1);

    [a[i], a[j]] = [a[j], a[i]];

  }

  return a;

}

function begin() {

  g = {

    hp: 8, oil: 4, bottle: "빈 병", crab: false, charm: false,

    tongue: false, scene: "dock", step: 0, message: "",

    rooms: shuffle(["spring", "moths", "shrine", "knots"]).slice(0, 2)

  };

  byId("log").replaceChildren();

  render();

}

function record(text) {

  g.message = text;

  const li = document.createElement("li");

  li.textContent = text;

  byId("log").append(li);

}

function move(scene, text) {

  if (g.hp <= 0) {

    g.hp = 0;

    g.scene = "lost";

    record(text + " 더는 몸을 움직일 힘이 없다.");

  } else {

    g.scene = scene;

    record(text);

  }

  render();

}

function heal() {

  const old = g.hp;

  g.hp = Math.min(8, g.hp + 3);

  return "체력 " + (g.hp - old) + " 회복.";

}

function drink() {

  if (g.bottle !== "약병" || g.hp >= 8 ||

      g.scene === "won" || g.scene === "lost") return;

  g.bottle = "빈 병";

  record("붉은 약을 마셨다. " + heal());

  render();

}

function nextRoom(text) {

  g.step++;

  move(g.step < g.rooms.length ? "room" : "bell", text);

}

function takeTongue(text) {

  if (g.hp > 0) g.tongue = true;

  move("return", text);

}

function page(place, title, story, choices) {

  return { place, title, story, choices };

}

function roomPage() {

  const place = "지하 2층 · 방 " + (g.step + 1) + "/2";

  switch (g.rooms[g.step]) {

    case "spring":

      return page(place, "소금 약방",

        "붉은 약수가 한 방울씩 떨어진다. 돌바닥에 닿은 방울은 금세 하얀 소금이 된다.",

        [

          choice("손으로 받아 마신다 · 체력 최대 3 회복", () => {

            nextRoom("따뜻한 물이 목을 타고 내려간다. " + heal());

          }),

          choice("빈 병에 약을 담는다", () => {

            g.bottle = "약병"; nextRoom("나중을 위해 약 한 병을 챙겼다.");

          }, g.bottle === "빈 병"),

          choice("약사의 등잔을 비운다 · 기름 +1", () => {

            g.oil++; nextRoom("등잔 바닥에 남은 기름을 옮겼다.");

          })

        ]);

    case "moths":

      return page(place, "등불나방 서고",

        "책처럼 접힌 날개 수백 쌍이 천장에 매달려 있다. 그 밑에는 기름 항아리가 놓여 있다.",

        [

          choice("등불을 가리고 살금살금 지나간다 · 안전", () => {

            nextRoom("나방 한 마리만 눈을 떴다가 다시 책처럼 접혔다.");

          }),

          choice("항아리를 가져온다 · 기름 +3, 체력 -2", () => {

            g.oil += 3; g.hp -= 2; nextRoom("날갯가루에 손등이 데었지만 기름을 얻었다.");

          })

        ]);

    case "shrine":

      return page(place, "귀를 막은 석상",

        "석상은 한 손으로 귀를 막고 다른 손에는 작은 조개를 쥐었다. 제단에는 ‘견딜 수 없는 소리를 담아라’라고 새겨져 있다.",

        [

          choice("조개 부적을 챙긴다 · 종루에서 사용", () => {

            g.charm = true; nextRoom("손목에 찬 조개 안쪽이 쥐 죽은 듯 고요하다.");

          }),

          choice("제단의 약초를 씹는다 · 체력 최대 3 회복", () => {

            nextRoom("쓴맛 뒤에 박하 향이 돈다. " + heal());

          })

        ]);

    default:

      return page(place, "숨 쉬는 매듭",

        "밧줄로 엮인 문이 숨을 들이쉬듯 조여든다. 문 건너편의 낡은 등잔에 기름이 출렁인다.",

        [

          choice("매듭 하나를 태운다 · 기름 -1", () => {

            g.oil--; nextRoom("매듭 하나가 풀리자 문 전체가 실타래처럼 무너졌다.");

          }, g.oil >= 1),

          choice("틈으로 기어가 등잔을 챙긴다 · 체력 -1, 기름 +2", () => {

            g.hp--; g.oil += 2; nextRoom("밧줄이 팔을 긁었다. 건너편 등잔에서 기름을 챙겼다.");

          })

        ]);

  }

}

function getPage() {

  switch (g.scene) {

    case "dock":

      return page("지하 1층 · 두레박 선착장", "눈먼 게와 사다리",

        "첫 번째 종에 마을이 깨어났다. 두 번째 종에 모두가 이름을 잊었다. 세 번째 종이 울렸을 때, 당신은 이미 우물 속이었다.\n\n눈먼 게가 등불에 집게를 뻗는다. 등껍질의 글씨는 ‘불빛을 먹이면 길을 안내함’. 왼쪽에는 약방 표시가, 오른쪽에는 반쯤 잠긴 사다리가 보인다.",

        [

          choice("게에게 불빛을 먹인다 · 기름 -1, 길잡이 획득", () => {

            g.oil--; g.crab = true;

            move("room", "게가 장화 위에 올라탔다. 집게가 마른 계단을 가리킨다.");

          }),

          choice("빈 병으로 물소리를 낸다 · 절반 확률로 병을 잃음", () => {

            const lost = pick(2) === 0;

            if (lost) g.bottle = "없음";

            move("room", lost ? "물속의 손이 병을 낚아챘다. 그 틈에 내려왔다."

                              : "물속의 손이 소리를 쫓는 사이 병까지 건졌다.");

          }),

          choice("왼쪽 약방을 들른다 · 약병 획득, 기름 -2", () => {

            g.oil -= 2; g.bottle = "약병";

            move("room", "빈 병을 붉은 약으로 채웠다. 기다리는 동안 등불은 기름을 태웠다.");

          })

        ]);

    case "room": return roomPage();

    case "bell":

      return page("지하 3층 · 잠긴 종루", "거꾸로 매달린 종",

        "놋쇠로 만든 종의 혀에 마을 사람들의 이름이 빼곡하다. 마지막 빈자리에는 방금 당신 이름의 첫 획이 새겨졌다.",

        [

          choice("경첩에 기름을 붓는다 · 기름 -2", () => {

            g.oil -= 2; takeTongue("혀가 소리 없이 빠져나왔다. 돌아갈 시간이다.");

          }, g.oil >= 2),

          choice("조개 부적에 소리를 가둔다 · 부적 소모", () => {

            g.charm = false; takeTongue("조개가 마지막 울림을 삼켰다. 종의 혀가 손에 떨어졌다.");

          }, g.charm),

          choice("두 손으로 잡아 뜯는다 · 체력 -3", () => {

            g.hp -= 3; takeTongue("금속이 찢어지는 소리가 온몸을 흔들었다.");

          })

        ]);

    case "return":

      return page("귀환 · 지하 2층", "차오르는 물",

        "내려온 계단은 이미 물에 잠겼다. 수면 아래 희미한 발자국이 보인다. 천장에는 어깨 하나 겨우 들어갈 배수구가 있다.",

        [

          choice("게가 두드리는 벽을 민다 · 길잡이 필요", () => {

            move("shaft", "숨은 문이 열렸다. 눈먼 게가 먼저 선착장으로 기어갔다.");

          }, g.crab),

          choice("물속 발자국을 비춘다 · 기름 -1", () => {

            g.oil--; move("shaft", "발자국을 밟을 때마다 물속에서 돌계단이 솟았다.");

          }, g.oil >= 1),

          choice("배수구로 기어오른다 · 체력 -2", () => {

            g.hp -= 2; move("shaft", "거친 돌에 무릎이 쓸렸다.");

          })

        ]);

    case "shaft":

      return page("귀환 · 지하 1층", "마지막 두레박",

        "우물 아가리에 새벽빛이 번진다. 기울어진 두레박의 작은 균형추가 비어 있다. 무게를 조금만 채우면 올라갈 수 있다.",

        [

          choice("기름 든 등불을 균형추에 건다 · 등불 소모", () => {

            g.oil = 0; move("won", "등불이 아래로 멀어질수록 하늘이 가까워졌다.");

          }, g.oil >= 1),

          choice("병에 물을 채워 균형추에 건다 · 병 소모", () => {

            g.bottle = "없음"; move("won", "물이 찰랑이는 소리를 뒤로하고 우물 밖으로 나왔다.");

          }, g.bottle !== "없음"),

          choice("젖은 밧줄을 타고 오른다 · 체력 -2", () => {

            g.hp -= 2;

            move("won", g.hp > 0 ? "마지막 힘으로 우물 턱을 움켜쥐었다." : "손끝에서 밧줄이 미끄러졌다.");

          })

        ]);

    case "won":

      return page("탐험 완료", "이름이 돌아온 아침",

        "풀밭에 놓인 놋쇠 혀에서 이름들이 이슬처럼 흩어진다. 등 뒤에서 누군가 당신의 이름을 부른다."

        + (g.crab ? "\n\n장화 위에서 집게가 두 번 딱딱거린다. 이 녀석에게도 이름을 지어 줘야겠다." : ""),

        [choice("새로운 우물에 도전한다", begin)]);

    default:

      return page("탐험 종료", "우물이 기억하는 이름",

        "선착장의 눈먼 게가 등껍질에 새 글씨를 새긴다. 다음 탐험가가 돌아갈 길을 찾을 수 있도록.",

        [choice("다시 도전한다 · 방 배치 변경", begin)]);

  }

}

function render() {

  const p = getPage();

  const stats = ["체력 " + g.hp + "/8", "기름 " + g.oil, "병: " + g.bottle];

  if (g.crab) stats.push("동료: 눈먼 게");

  if (g.charm) stats.push("조개 부적");

  if (g.tongue) stats.push("종의 혀");

  byId("stats").replaceChildren();

  for (const text of stats) {

    const tag = document.createElement("span");

    tag.textContent = text;

    byId("stats").append(tag);

  }

  byId("place").textContent = p.place;

  byId("title").textContent = p.title;

  byId("story").textContent = p.story;

  byId("event").textContent = g.message;

  current = p.choices;

  byId("choices").replaceChildren();

  current.forEach((action, i) => {

    const button = document.createElement("button");

    button.type = "button";

    button.textContent = (i + 1) + ". " + action.label;

    button.disabled = !action.enabled;

    button.onclick = action.run;

    byId("choices").append(button);

  });

  byId("drink").disabled = g.bottle !== "약병" || g.hp >= 8 ||

                           g.scene === "won" || g.scene === "lost";

}

byId("drink").onclick = drink;

document.addEventListener("keydown", e => {

  if (e.repeat || e.altKey || e.ctrlKey || e.metaKey) return;

  if (["1", "2", "3"].includes(e.key)) {

    const action = current[Number(e.key) - 1];

    if (action && action.enabled) {

      e.preventDefault();

      action.run();

    }

  } else if (e.key.toLowerCase() === "h") {

    drink();

  }

});

begin();

</script>

</body>

</html>
