---
---

<div class="qp-home" markdown="0">
  <div class="qp-hero">
    <div class="qp-words">
      <div class="qp-kicker">Department of Psychology</div>
      <h1>Quantitative<br>Psychology<br><em>Laboratory</em></h1>
      <p class="qp-intro">At Chung-Ang University, we study how to measure psychological traits and how to interpret test scores. Our lab is led by Professor Minju Hong.</p>
      <div class="qp-actions">
        <a class="qp-primary" href="{{ '/research/' | relative_url }}">View publications <span aria-hidden="true">→</span></a>
        <a class="qp-plain" href="{{ '/team/' | relative_url }}">Meet the team <span aria-hidden="true">→</span></a>
      </div>
    </div>
    <div class="qp-plot" aria-hidden="true"></div>
  </div>
  <div class="qp-focus">
    <div class="qp-kicker">Research focus</div>
    <div class="qp-area">
      <h2>Psychometrics</h2>
      <p>How can we tell whether a questionnaire measures what it was designed to measure?</p>
    </div>
    <div class="qp-area">
      <h2>Quantitative methods</h2>
      <p>How can statistical models help us understand differences between people?</p>
    </div>
  </div>
</div>

<style>
/* CAU QP Lab · This style block is loaded only on the homepage. */
:root {
  --qp-bg: #f8f9fc;
  --qp-ink: #10294c;
  --qp-copy: #40536b;
  --qp-blue: #1758c4;
  --qp-rule: #d1ddec;
  --qp-sans: -apple-system, BlinkMacSystemFont, "Segoe UI", Arial, sans-serif;
  --qp-serif: Georgia, "Times New Roman", serif;
  --qp-width: 1160px;
  --qp-side: max(6vw, calc((100% - var(--qp-width)) / 2));
}
html[data-dark="true"], body[data-dark="true"] {
  --qp-bg: #0e1c31;
  --qp-ink: #f0f4ff;
  --qp-copy: #c7d3e6;
  --qp-blue: #91bbff;
  --qp-rule: #324866;
}
main > section.background, header.background[data-big] {
  background: var(--qp-bg) !important;
  color: var(--qp-ink);
  box-sizing: border-box;
  padding: 0 var(--qp-side);
}
main > section.background::before, header.background[data-big]::before, footer.background::before { display: none !important; }
header.background[data-big] {
  position: relative !important;
  display: flex;
  flex-direction: row;
  justify-content: space-between;
  align-items: center;
  padding-block: 23px;
  gap: 16px;
  border-bottom: 1px solid var(--qp-rule);
  box-shadow: none;
}
header[data-big] a.home {
  display: flex;
  flex-direction: row;
  align-items: center;
  gap: 13px;
  flex: 0 0 auto;
  text-decoration: none;
  color: var(--qp-ink);
}
header[data-big] .home .logo {
  display: block;
  width: 46px;
  height: 46px;
  background: center / contain no-repeat url("data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHhtbG5zOnhsaW5rPSJodHRwOi8vd3d3LnczLm9yZy8xOTk5L3hsaW5rIiB2aWV3Qm94PSIwIDAgNTAgNTAiPjxyZWN0IHdpZHRoPSI1MCIgaGVpZ2h0PSI1MCIgcng9IjEyIiBmaWxsPSIjMTU0ZWFjIi8+PGcgc3Ryb2tlLWxpbmVjYXA9InJvdW5kIiBmaWxsPSJub25lIiBzdHJva2Utd2lkdGg9IjIuNiI+PHBhdGggZD0iTTcgMzRDMjAgMzQgMTcgMTIgMjYgMTJTMzIgMzQgNDQgMzQiIHN0cm9rZT0iI2ZmZiIvPjxwYXRoIGQ9Ik03IDM0QzE3IDM0IDE2IDIyIDIzIDIyUzMwIDM0IDQzIDM0IiBzdHJva2U9IiM4M2Q5ZmEiLz48L2c+PGNpcmNsZSByPSIzIiBjeD0iMzgiIGN5PSIxMiIgZmlsbD0iIzk1ZTZmYSIvPjwvc3ZnPg==");
}
header[data-big] .home .logo > * { display: none; }
header[data-big] .home .title-text {
  display:flex;
  flex-direction: column;
  align-items: flex-start;
  gap: 4px;
  font-family: var(--qp-sans);
  line-height: 1.15;
}
header[data-big] .home .title { font-size: 22px; font-weight: 700; letter-spacing: -.04em; }
header[data-big] .home .subtitle { color: var(--qp-copy); font-size: 13px; font-weight: 400; opacity: 1; }
header[data-big] nav {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  justify-content: center;
  gap: clamp(14px, 2.2vw, 34px);
}
header[data-big] nav a {
  color: var(--qp-ink);
  text-transform: none;
  font: 500 15px/1.5 var(--qp-sans);
  padding: 6px 0;
  text-decoration: none;
}
header[data-big] nav a:hover, .qp-home .qp-plain:hover { color: var(--qp-blue); text-decoration: underline; text-underline-offset: 5px; }
.qp-home {
  margin: 0 auto !important;
  padding: 0;
  text-align: left;
  color: var(--qp-ink);
  font-family: var(--qp-sans);
}
.qp-home .qp-hero {
  display: grid;
  grid-template-columns: 46fr 54fr;
  align-items: center;
  padding: clamp(54px, 6vw, 88px) 0;
  gap: 12px;
}
.qp-home .qp-kicker {
  display: flex;
  align-items: center;
  gap: 12px;
  color: var(--qp-blue);
  text-transform: uppercase;
  font: 600 11px/1.55 var(--qp-sans);
  letter-spacing: .155em;
}
.qp-home .qp-kicker::before {
  content: "";
  display: block;
  width: 27px;
  height: 2px;
  background: currentColor;
}
.qp-home h1, .qp-home h2 {
  margin: 0;
  padding: 0;
  border: none;
  display: block;
  text-transform: none;
  text-align: left;
  color: var(--qp-ink);
  font-family: var(--qp-serif);
  font-weight: 400;
  text-wrap: initial;
  word-break: normal;
  overflow-wrap: normal;
}
.qp-home h1 {
  font-size: clamp(47px, 6.5vw, 87px);
  letter-spacing: -.049em;
  line-height: .99;
  margin: 23px 0 25px;
}
.qp-home h1 em { font-style: italic; color: var(--qp-blue); }
.qp-home p {
  margin: 0;
  color: var(--qp-copy);
  font: 400 16px/1.7 var(--qp-sans);
  text-align: left;
  text-wrap: pretty;
}
.qp-home .qp-intro { max-width: 445px; font-size: clamp(16px, 1.27vw, 18px); }
.qp-home .qp-actions {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  gap: 12px 27px;
  margin-top: 30px;
}
.qp-home .qp-actions a {
  display: inline-flex;
  align-items: center;
  gap: 12px;
  font: 600 14px/1.25 var(--qp-sans);
  text-decoration: none;
  color: var(--qp-ink);
  min-height: 46px;
  white-space: nowrap;
}
.qp-home .qp-actions a span { font: 400 21px/1 Arial, sans-serif; }
.qp-home .qp-actions a.qp-primary { background: #174fac; color: #fff; padding: 0 19px; border-radius: 5px; }
.qp-home .qp-actions a.qp-primary:hover { background: #103a85; }
.qp-home .qp-actions a.qp-plain:hover { text-decoration: underline; text-underline-offset: 5px; }
.qp-home a:focus-visible, header[data-big] a:focus-visible { outline: 3px solid var(--qp-blue); outline-offset: 5px; }
.qp-home .qp-plot {
  width: 100%;
  aspect-ratio: 600/480;
  background: center / contain no-repeat url("data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHhtbG5zOnhsaW5rPSJodHRwOi8vd3d3LnczLm9yZy8xOTk5L3hsaW5rIiB2aWV3Qm94PSIwIDAgNjAwIDQ4MCI+PGRlZnM+PHBhdHRlcm4gaWQ9ImRvdHMiIHBhdHRlcm5Vbml0cz0idXNlclNwYWNlT25Vc2UiIHdpZHRoPSIxNiIgaGVpZ2h0PSIxNiIgeD0iMTQiIHk9IjEyIj48Y2lyY2xlIGN4PSIwLjkiIGN5PSIwLjkiIHI9Ii45IiBmaWxsPSIjOGNhZGQxIiBvcGFjaXR5PSIuNjUiLz48L3BhdHRlcm4+PHBhdGggaWQ9ImJlbGwiIGQ9Ik0yMC40IDM2My4zQzI5LjUgMzYzIDM4LjUgMzYyLjUgNDcuNiAzNjEuNEM1Ni43IDM2MC4zIDY1LjcgMzU4LjYgNzQuOCAzNTUuNkM4My45IDM1Mi42IDkyLjkgMzQ4LjEgMTAyIDM0MS4zQzExMS4xIDMzNC41IDEyMC4xIDMyNS4yIDEyOS4yIDMxMi44QzEzOC4zIDMwMC41IDE0Ny4zIDI4NS4xIDE1Ni40IDI2Ny43QzE2NS41IDI1MC4zIDE3NC41IDIzMSAxODMuNiAyMTIuOEMxOTIuNyAxOTQuNiAyMDEuNyAxNzcuNyAyMTAuOCAxNjUuN0MyMTkuOSAxNTMuOCAyMjguOSAxNDcgMjM4IDE0N0MyNDcuMSAxNDcgMjU2LjEgMTUzLjggMjY1LjIgMTY1LjdDMjc0LjMgMTc3LjcgMjgzLjMgMTk0LjYgMjkyLjQgMjEyLjhDMzAxLjUgMjMxIDMxMC41IDI1MC4zIDMxOS42IDI2Ny43QzMyOC43IDI4NS4xIDMzNy43IDMwMC41IDM0Ni44IDMxMi44QzM1NS45IDMyNS4yIDM2NC45IDMzNC41IDM3NCAzNDEuM0MzODMuMSAzNDguMSAzOTIuMSAzNTIuNiA0MDEuMiAzNTUuNkM0MTAuMyAzNTguNiA0MTkuMyAzNjAuMyA0MjguNCAzNjEuNEM0MzcuNSAzNjIuNSA0NDYuNSAzNjMgNDU1LjYgMzYzLjMiLz48bGluZWFyR3JhZGllbnQgaWQ9ImZpbGwiIHgxPSIwIiB4Mj0iMCIgeTE9IjAiIHkyPSIxIj48c3RvcCBzdG9wLWNvbG9yPSIjYTZjYWZmIiBzdG9wLW9wYWNpdHk9Ii42Ii8+PHN0b3Agb2Zmc2V0PSIxIiBzdG9wLWNvbG9yPSIjZDllZmZmIiBzdG9wLW9wYWNpdHk9Ii4xOCIvPjwvbGluZWFyR3JhZGllbnQ+PC9kZWZzPgo8cmVjdCB4PSI5IiB5PSIxMCIgd2lkdGg9IjU4OCIgaGVpZ2h0PSI0MDEiIGZpbGw9InVybCgjZG90cykiLz48ZyBmaWxsPSJub25lIiBzdHJva2U9IiNhZWM2ZGYiIHN0cm9rZS13aWR0aD0iLjkiPjxwYXRoIGQ9Ik00NiAzNjRsMTI1IC05NSIvPjxwYXRoIGQ9Ik0xMTAgMzY0bDEyNSAtOTUiLz48cGF0aCBkPSJNMTc0IDM2NGwxMjUgLTk1Ii8+PHBhdGggZD0iTTIzOCAzNjRsMTI1IC05NSIvPjxwYXRoIGQ9Ik0zMDIgMzY0bDEyNSAtOTUiLz48cGF0aCBkPSJNMzY2IDM2NGwxMjUgLTk1Ii8+PHBhdGggZD0iTTQzMCAzNjRsMTI1IC05NSIvPjxwYXRoIGQ9Ik00NiAzNjRoMzg0Ii8+PHBhdGggZD0iTTcxIDM0NWgzODQiLz48cGF0aCBkPSJNOTYgMzI2aDM4NCIvPjxwYXRoIGQ9Ik0xMjEgMzA3aDM4NCIvPjxwYXRoIGQ9Ik0xNDYgMjg4aDM4NCIvPjxwYXRoIGQ9Ik0xNzEgMjY5aDM4NCIvPjwvZz48ZyBmaWxsPSJub25lIiBzdHJva2Utd2lkdGg9IjEuMyI+PHVzZSB4bGluazpocmVmPSIjYmVsbCIgdHJhbnNmb3JtPSJ0cmFuc2xhdGUoMTI1LjAgLTk1LjApIiBzdHJva2U9IiMzMGI5ZGQiIGZpbGw9InVybCgjZmlsbCkiLz48dXNlIHhsaW5rOmhyZWY9IiNiZWxsIiB0cmFuc2Zvcm09InRyYW5zbGF0ZSgxMjEuMSAtOTIuMCkiIHN0cm9rZT0iIzJmYjVkYyIvPjx1c2UgeGxpbms6aHJlZj0iI2JlbGwiIHRyYW5zZm9ybT0idHJhbnNsYXRlKDExNy4yIC04OS4xKSIgc3Ryb2tlPSIjMmViMmRhIi8+PHVzZSB4bGluazpocmVmPSIjYmVsbCIgdHJhbnNmb3JtPSJ0cmFuc2xhdGUoMTEzLjMgLTg2LjEpIiBzdHJva2U9IiMyZGFlZDkiLz48dXNlIHhsaW5rOmhyZWY9IiNiZWxsIiB0cmFuc2Zvcm09InRyYW5zbGF0ZSgxMDkuNCAtODMuMSkiIHN0cm9rZT0iIzJiYWFkOCIvPjx1c2UgeGxpbms6aHJlZj0iI2JlbGwiIHRyYW5zZm9ybT0idHJhbnNsYXRlKDEwNS41IC04MC4yKSIgc3Ryb2tlPSIjMmFhNmQ2Ii8+PHVzZSB4bGluazpocmVmPSIjYmVsbCIgdHJhbnNmb3JtPSJ0cmFuc2xhdGUoMTAxLjYgLTc3LjIpIiBzdHJva2U9IiMyOWEzZDUiLz48dXNlIHhsaW5rOmhyZWY9IiNiZWxsIiB0cmFuc2Zvcm09InRyYW5zbGF0ZSg5Ny43IC03NC4yKSIgc3Ryb2tlPSIjMjg5ZmQzIi8+PHVzZSB4bGluazpocmVmPSIjYmVsbCIgdHJhbnNmb3JtPSJ0cmFuc2xhdGUoOTMuOCAtNzEuMikiIHN0cm9rZT0iIzI3OWJkMiIvPjx1c2UgeGxpbms6aHJlZj0iI2JlbGwiIHRyYW5zZm9ybT0idHJhbnNsYXRlKDg5LjggLTY4LjMpIiBzdHJva2U9IiMyNjk4ZDEiLz48dXNlIHhsaW5rOmhyZWY9IiNiZWxsIiB0cmFuc2Zvcm09InRyYW5zbGF0ZSg4NS45IC02NS4zKSIgc3Ryb2tlPSIjMjQ5NGNmIi8+PHVzZSB4bGluazpocmVmPSIjYmVsbCIgdHJhbnNmb3JtPSJ0cmFuc2xhdGUoODIuMCAtNjIuMykiIHN0cm9rZT0iIzIzOTBjZSIvPjx1c2UgeGxpbms6aHJlZj0iI2JlbGwiIHRyYW5zZm9ybT0idHJhbnNsYXRlKDc4LjEgLTU5LjQpIiBzdHJva2U9IiMyMjhjY2MiLz48dXNlIHhsaW5rOmhyZWY9IiNiZWxsIiB0cmFuc2Zvcm09InRyYW5zbGF0ZSg3NC4yIC01Ni40KSIgc3Ryb2tlPSIjMjE4OWNiIi8+PHVzZSB4bGluazpocmVmPSIjYmVsbCIgdHJhbnNmb3JtPSJ0cmFuc2xhdGUoNzAuMyAtNTMuNCkiIHN0cm9rZT0iIzIwODVjYSIvPjx1c2UgeGxpbms6aHJlZj0iI2JlbGwiIHRyYW5zZm9ybT0idHJhbnNsYXRlKDY2LjQgLTUwLjUpIiBzdHJva2U9IiMxZjgxYzgiLz48dXNlIHhsaW5rOmhyZWY9IiNiZWxsIiB0cmFuc2Zvcm09InRyYW5zbGF0ZSg2Mi41IC00Ny41KSIgc3Ryb2tlPSIjMWU3ZWM3Ii8+PHVzZSB4bGluazpocmVmPSIjYmVsbCIgdHJhbnNmb3JtPSJ0cmFuc2xhdGUoNTguNiAtNDQuNSkiIHN0cm9rZT0iIzFjN2FjNiIvPjx1c2UgeGxpbms6aHJlZj0iI2JlbGwiIHRyYW5zZm9ybT0idHJhbnNsYXRlKDU0LjcgLTQxLjYpIiBzdHJva2U9IiMxYjc2YzQiLz48dXNlIHhsaW5rOmhyZWY9IiNiZWxsIiB0cmFuc2Zvcm09InRyYW5zbGF0ZSg1MC44IC0zOC42KSIgc3Ryb2tlPSIjMWE3MmMzIi8+PHVzZSB4bGluazpocmVmPSIjYmVsbCIgdHJhbnNmb3JtPSJ0cmFuc2xhdGUoNDYuOSAtMzUuNikiIHN0cm9rZT0iIzE5NmZjMiIvPjx1c2UgeGxpbms6aHJlZj0iI2JlbGwiIHRyYW5zZm9ybT0idHJhbnNsYXRlKDQzLjAgLTMyLjcpIiBzdHJva2U9IiMxODZiYzAiLz48dXNlIHhsaW5rOmhyZWY9IiNiZWxsIiB0cmFuc2Zvcm09InRyYW5zbGF0ZSgzOS4xIC0yOS43KSIgc3Ryb2tlPSIjMTc2N2JmIi8+PHVzZSB4bGluazpocmVmPSIjYmVsbCIgdHJhbnNmb3JtPSJ0cmFuc2xhdGUoMzUuMiAtMjYuNykiIHN0cm9rZT0iIzE1NjNiZCIvPjx1c2UgeGxpbms6aHJlZj0iI2JlbGwiIHRyYW5zZm9ybT0idHJhbnNsYXRlKDMxLjIgLTIzLjgpIiBzdHJva2U9IiMxNDYwYmMiLz48dXNlIHhsaW5rOmhyZWY9IiNiZWxsIiB0cmFuc2Zvcm09InRyYW5zbGF0ZSgyNy4zIC0yMC44KSIgc3Ryb2tlPSIjMTM1Y2JiIi8+PHVzZSB4bGluazpocmVmPSIjYmVsbCIgdHJhbnNmb3JtPSJ0cmFuc2xhdGUoMjMuNCAtMTcuOCkiIHN0cm9rZT0iIzEyNThiOSIvPjx1c2UgeGxpbms6aHJlZj0iI2JlbGwiIHRyYW5zZm9ybT0idHJhbnNsYXRlKDE5LjUgLTE0LjgpIiBzdHJva2U9IiMxMTU1YjgiLz48dXNlIHhsaW5rOmhyZWY9IiNiZWxsIiB0cmFuc2Zvcm09InRyYW5zbGF0ZSgxNS42IC0xMS45KSIgc3Ryb2tlPSIjMTA1MWI2Ii8+PHVzZSB4bGluazpocmVmPSIjYmVsbCIgdHJhbnNmb3JtPSJ0cmFuc2xhdGUoMTEuNyAtOC45KSIgc3Ryb2tlPSIjMGU0ZGI1Ii8+PHVzZSB4bGluazpocmVmPSIjYmVsbCIgdHJhbnNmb3JtPSJ0cmFuc2xhdGUoNy44IC01LjkpIiBzdHJva2U9IiMwZDQ5YjQiLz48dXNlIHhsaW5rOmhyZWY9IiNiZWxsIiB0cmFuc2Zvcm09InRyYW5zbGF0ZSgzLjkgLTMuMCkiIHN0cm9rZT0iIzBjNDZiMiIvPjx1c2UgeGxpbms6aHJlZj0iI2JlbGwiIHRyYW5zZm9ybT0idHJhbnNsYXRlKDAuMCAtMC4wKSIgc3Ryb2tlPSIjMGI0MmIxIi8+PC9nPjx1c2UgeGxpbms6aHJlZj0iI2JlbGwiIGZpbGw9InVybCgjZmlsbCkiIHN0cm9rZT0iIzEwM2M5NCIgc3Ryb2tlLXdpZHRoPSIyLjciLz48ZyBzdHJva2U9IiM1MDZlOTMiPjxwYXRoIGQ9Ik0xOCAzNjRINDYyIiAvPjxwYXRoIGQ9Ik0yMzggMTQ3VjM2NCIgc3Ryb2tlLWRhc2hhcnJheT0iNCA1Ii8+PC9nPjxwYXRoIGQ9Ik0xMTAgMzY0djciIHN0cm9rZT0iIzQzNjI4OSIvPjx0ZXh0IHg9IjExMCIgeT0iMzkxIiBmb250LXNpemU9IjE2LjUiIGZvbnQtZmFtaWx5PSJHZW9yZ2lhLHNlcmlmIiBmb250LXN0eWxlPSJpdGFsaWMiIHRleHQtYW5jaG9yPSJtaWRkbGUiIGZpbGw9IiMzNDU2ODQiPs684oiSMs+DPC90ZXh0PjxjaXJjbGUgY3g9IjE3NCIgY3k9IjIzMi4zODI4NDY4NDIzNTg1NiIgcj0iNC44IiBmaWxsPSIjMTI0MDhmIiBzdHJva2U9IndoaXRlIiBzdHJva2Utd2lkdGg9IjIiLz48cGF0aCBkPSJNMTc0IDM2NHY3IiBzdHJva2U9IiM0MzYyODkiLz48dGV4dCB4PSIxNzQiIHk9IjM5MSIgZm9udC1zaXplPSIxNi41IiBmb250LWZhbWlseT0iR2VvcmdpYSxzZXJpZiIgZm9udC1zdHlsZT0iaXRhbGljIiB0ZXh0LWFuY2hvcj0ibWlkZGxlIiBmaWxsPSIjMzQ1Njg0Ij7OvOKIks+DPC90ZXh0PjxjaXJjbGUgY3g9IjIzOCIgY3k9IjE0Ny4wIiByPSI0LjgiIGZpbGw9IiMxMjQwOGYiIHN0cm9rZT0id2hpdGUiIHN0cm9rZS13aWR0aD0iMiIvPjxwYXRoIGQ9Ik0yMzggMzY0djciIHN0cm9rZT0iIzQzNjI4OSIvPjx0ZXh0IHg9IjIzOCIgeT0iMzkxIiBmb250LXNpemU9IjE2LjUiIGZvbnQtZmFtaWx5PSJHZW9yZ2lhLHNlcmlmIiBmb250LXN0eWxlPSJpdGFsaWMiIHRleHQtYW5jaG9yPSJtaWRkbGUiIGZpbGw9IiMzNDU2ODQiPs68PC90ZXh0PjxjaXJjbGUgY3g9IjMwMiIgY3k9IjIzMi4zODI4NDY4NDIzNTg1NiIgcj0iNC44IiBmaWxsPSIjMTI0MDhmIiBzdHJva2U9IndoaXRlIiBzdHJva2Utd2lkdGg9IjIiLz48cGF0aCBkPSJNMzAyIDM2NHY3IiBzdHJva2U9IiM0MzYyODkiLz48dGV4dCB4PSIzMDIiIHk9IjM5MSIgZm9udC1zaXplPSIxNi41IiBmb250LWZhbWlseT0iR2VvcmdpYSxzZXJpZiIgZm9udC1zdHlsZT0iaXRhbGljIiB0ZXh0LWFuY2hvcj0ibWlkZGxlIiBmaWxsPSIjMzQ1Njg0Ij7OvCvPgzwvdGV4dD48cGF0aCBkPSJNMzY2IDM2NHY3IiBzdHJva2U9IiM0MzYyODkiLz48dGV4dCB4PSIzNjYiIHk9IjM5MSIgZm9udC1zaXplPSIxNi41IiBmb250LWZhbWlseT0iR2VvcmdpYSxzZXJpZiIgZm9udC1zdHlsZT0iaXRhbGljIiB0ZXh0LWFuY2hvcj0ibWlkZGxlIiBmaWxsPSIjMzQ1Njg0Ij7OvCsyz4M8L3RleHQ+PGcgZmlsbD0iIzI0NTg5NSI+PGNpcmNsZSBjeD0iMzYzIiBjeT0iNTIiIHI9IjQuNyIvPjxwYXRoIGQ9Ik0zNjMgNTJINDI1IiBzdHJva2U9IiMyNDU4OTUiIHN0cm9rZS13aWR0aD0iMSIvPjx0ZXh0IHg9IjQzNiIgeT0iNTgiIGZvbnQtZmFtaWx5PSJHZW9yZ2lhLCBzZXJpZiIgZm9udC1zaXplPSIyMCIgZm9udC1zdHlsZT0iaXRhbGljIj5OICjOvCwgz4PCsik8L3RleHQ+PC9nPjwvc3ZnPg==");
}
html[data-dark="true"] .qp-plot, body[data-dark="true"] .qp-plot { filter: invert(1) hue-rotate(180deg) saturate(1.5); }
.qp-home .qp-focus {
  padding: 48px 0 68px;
  border-top: 1px solid var(--qp-rule);
  display: grid;
  grid-template-columns: .65fr 1fr 1fr;
  align-items: start;
  gap: 5%;
}
.qp-home .qp-focus .qp-kicker { margin: 9px 0 0; }
.qp-home h2 { font-size: clamp(25px,2.25vw,31px); letter-spacing: -.035em; line-height: 1.2; margin-bottom: 13px; }
.qp-home .qp-area p { font-size: 15px; }
footer.background { background: #10294c !important; color: #fff; padding-block: 30px; }
@media (max-width: 860px) {
  header.background[data-big] { flex-direction: column; gap: 12px; padding-block: 18px 10px; }
  header[data-big] nav { gap: 4px 18px; }
  header[data-big] nav a { font-size: 14px; }
  .qp-home .qp-hero { grid-template-columns: 1fr 1fr; }
  .qp-home .qp-actions { gap: 8px 14px; }
  .qp-home .qp-actions a { font-size: 13px; gap: 6px; }
  .qp-home .qp-actions a.qp-primary { padding: 0 13px; }
  .qp-home .qp-focus { grid-template-columns: 1fr 1fr; gap: 26px; }
  .qp-home .qp-focus .qp-kicker { grid-column: 1/-1; margin: 0; }
}
@media (max-width: 710px) {
  header[data-big] .home .title { font-size: 19px; }
  header[data-big] .home .logo { width: 39px; height: 39px; }
  header[data-big] nav { gap: 2px 3.4vw; }
  header[data-big] nav a { font-size: clamp(12px, 3.45vw, 14px); }
  .qp-home .qp-hero { display: block; padding: 44px 0 25px; }
  .qp-home h1 { font-size: clamp(44px, 12.4vw, 70px); margin: 19px 0; line-height: 1.02; }
  .qp-home .qp-kicker { letter-spacing: .10em; font-size: clamp(9px, 2.65vw, 10.5px); }
  .qp-home .qp-actions { margin-top: 21px; gap: 5px 17px; }
  .qp-home .qp-plot { max-width: 430px; margin: 20px auto 0; }
  .qp-home .qp-focus { grid-template-columns: 1fr; padding: 34px 0 46px; }
  .qp-home h2 { margin-bottom: 9px; }
}
</style>
