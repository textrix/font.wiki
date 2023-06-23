Welcome to the font wiki!

- Obsidian 나눔고딕코딩 설정
  - 윈도우 환경에서는 시스템에 직접 글꼴 설치하여 옵션에서 설정 가능
  - 안드로이드는 글꼴 설치 방법 없음
  - Obsidian의 css 이용해서 설정

```css
/* nanum-pen-script-regular - korean_latin */
@font-face {
  font-display: swap; /* Check https://developer.mozilla.org/en-US/docs/Web/CSS/@font-face/font-display for other options. */
  font-family: 'Nanum Gothic Coding';
  font-style: normal;
  font-weight: 400;
  src: url('https://textrix.github.io/font/NanumGothicCoding-Regular.ttf') format('truetype'); /* Chrome 36+, Opera 23+, Firefox 39+, Safari 12+, iOS 10+ */
}

body {
  --font-default: 'Nanum Gothic Coding';
  --font-monospace-default: 'Nanum Gothic Coding';
  --font-interface-override: '??';
  --font-interface-theme: '??';
  --font-interface: var(--font-interface-override), var(--font-interface-theme), var(--default-font, '??'), var(--font-default);
  --font-text-override: '??';
  --font-text-theme: '??';
  --font-text: var(--font-text-override), var(--font-text-theme), var(--font-interface);
  --font-monospace-override: '??';
  --font-monospace-theme: '??';
  --font-monospace: var(--font-monospace-override), var(--font-monospace-theme), var(--font-monospace-default);
  --font-text-size: 16px;
  --font-mermaid: var(--font-text);
}
```