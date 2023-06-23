Welcome to the font wiki!

- Obsidian 나눔고딕코딩 설정
  - 윈도우 환경에서는 시스템에 직접 글꼴 설치하여 옵션에서 설정 가능
  - 안드로이드는 글꼴 설치 방법 없음
  - Obsidian의 snippets에 css 추가하여 설정
  - https://forum.obsidian.md/t/name-of-default-monospace-font/55765 참조
```css
@font-face {
  font-display: swap;
  font-family: 'Nanum Gothic Coding';
  font-style: normal;
  font-weight: 400;
  src: url('https://textrix.github.io/font/NanumGothicCoding-Regular.ttf') format('truetype');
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