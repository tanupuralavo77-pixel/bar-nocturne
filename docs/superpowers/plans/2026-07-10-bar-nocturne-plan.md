# Bar NOCTURNE Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** 架空のジャズバー「Bar NOCTURNE」の公式サイトを、Astro + Tailwind CSSによる1ページのランディングページとして構築する。アールデコ×ヴィンテージジャズの世界観を、静的な上品さをベースに3つの演出(ヒーローのパララックス、コンセプトの罫線描画アニメーション、ギャラリーのスクロールリベール)だけに絞ったハイブリッドアプローチで表現する。

**Architecture:** Astro製の静的サイト。`BaseLayout` が共通の `<head>`(フォント読み込み)・`Header`・`Footer`・グローバルなスクロールリベール用IntersectionObserverスクリプトを提供し、`src/pages/index.astro` がセクションコンポーネント(Hero / Concept / Gallery / Access)を並べて1ページを組み立てる。ギャラリー画像はデータファイル(`src/data/gallery.ts`)からコンポーネントが描画する。フリー素材画像はUnsplashの直リンクURLを使用する(実写真素材はスコープ外のため)。

**Tech Stack:** Astro ^7.0.6, Tailwind CSS ^4.3.2 (`@tailwindcss/vite`), Node.js >=22.12.0, TypeScript(`astro/tsconfigs/strict`)

## Global Constraints

- プロジェクトルート: `/Users/bigketchup/Documents/Web制作/bar-nocturne/`(既にgit初期化済み)
- Node.js: `>=22.12.0`(`package.json` の `engines` に明記)
- 1ページ構成のランディングページ(サブページを作らない、アンカーリンクで遷移)
- 言語: `lang="ja"`、コンテンツは日本語
- ナビのアンカーリンク(`#concept` `#gallery` `#access`)と各セクションの `id` 属性は完全に一致させる
- 架空設定の値(店名・住所・電話番号・営業時間)は設計書 `docs/superpowers/specs/2026-07-10-bar-nocturne-design.md` に記載の値、および本計画書のTask 2/6で定義する値を正として使用する。実在の店舗と誤認されないよう、電話番号は明らかなプレースホルダー形式(`03-1234-5678`)を使用する
- 画像は以下のUnsplash直リンクURL(HTTP 200を確認済み)のみを使用し、他のURLを新たに追加しない:
  - ヒーロー背景: `https://images.unsplash.com/photo-1713973724182-0fe31a59b445`
  - ギャラリー1(店内): `https://images.unsplash.com/photo-1779551253007-428ee3108953`
  - ギャラリー2(サックス): `https://images.unsplash.com/photo-1641185867887-e8a0c79214b9`
  - ギャラリー3(カクテル): `https://images.unsplash.com/photo-1514359652734-6205dd477a1e`
  - ギャラリー4(ピアノ): `https://images.unsplash.com/photo-1733576966611-bb7a28dae5ad`
  - ギャラリー5(ウッドベース): `https://images.unsplash.com/photo-1760160741459-6c69336c5230`
- アニメーションは以下の3箇所のみに限定する(設計書のハイブリッド・アプローチに準拠): ①ヒーロー背景の軽いパララックス、②コンセプトのゴールド罫線描画、③ギャラリーのスクロールフェードイン。他のセクションに新たな装飾アニメーションを追加しない
- すべてのスクロールアニメーションは `prefers-reduced-motion: reduce` 時に即座に完了した状態(最終状態)で表示する。JavaScript無効環境でも、リベール対象要素はデフォルトで表示された状態にする(`.js` クラスの有無で制御する no-JSフォールバック方式)
- アニメーションは `transform` と `opacity`(および SVGの `stroke-dashoffset`)のみを使用し、レイアウトシフトを起こさない

---

### Task 1: プロジェクト基盤とTailwindテーマ・アニメーションユーティリティのセットアップ

**Files:**
- Create: `package.json`
- Create: `astro.config.mjs`
- Create: `tsconfig.json`
- Create: `.gitignore`
- Create: `src/styles/global.css`
- Create: `src/pages/index.astro`(仮の最小ページ。Task 2以降で正式な内容に置き換える)

**Interfaces:**
- Produces: Tailwindテーマトークン — `--font-display`(Poiret One), `--font-heading`(Cormorant Garamond), `--font-body`(Josefin Sans), `--color-charcoal-950/900/800`, `--color-cream-50`(メインテキスト), `--color-warmgray-400`(サブテキスト), `--color-gold-400/600`。これらのクラス名(例: `bg-charcoal-950`, `text-gold-400`, `text-warmgray-400`, `font-display`)は以降の全タスクで使用する。
- Produces: グローバルCSSクラス `.gold-line`(Concept罫線用、Task 4で使用)、`.gallery-item`(ギャラリー用、Task 5で使用)。両方とも `data-reveal` 属性と組み合わせて使用し、`.is-visible` クラスが付与されると表示状態に遷移する。`.js` クラスがルート要素に付いている場合のみアニメーション対象になり、付いていない場合(no-JS環境)はデフォルトで表示状態になる。
- Produces: npm scripts `dev` / `build` / `preview` / `astro`

- [ ] **Step 1: package.json を作成**

```json
{
  "name": "bar-nocturne",
  "type": "module",
  "version": "0.0.1",
  "engines": {
    "node": ">=22.12.0"
  },
  "scripts": {
    "dev": "astro dev",
    "build": "astro build",
    "preview": "astro preview",
    "astro": "astro"
  },
  "dependencies": {
    "@tailwindcss/vite": "^4.3.2",
    "astro": "^7.0.6",
    "tailwindcss": "^4.3.2"
  }
}
```

- [ ] **Step 2: astro.config.mjs を作成**

```javascript
// @ts-check
import { defineConfig } from 'astro/config';
import tailwindcss from '@tailwindcss/vite';

// https://astro.build/config
export default defineConfig({
  vite: {
    plugins: [tailwindcss()],
  },
});
```

- [ ] **Step 3: tsconfig.json を作成**

```json
{
  "extends": "astro/tsconfigs/strict",
  "include": [".astro/types.d.ts", "**/*"],
  "exclude": ["dist"]
}
```

- [ ] **Step 4: .gitignore を作成**

```
# build output
dist/
# generated types
.astro/

# dependencies
node_modules/

# logs
npm-debug.log*
yarn-debug.log*
yarn-error.log*
pnpm-debug.log*

# environment variables
.env
.env.production

# macOS-specific files
.DS_Store

# jetbrains setting folder
.idea/
```

- [ ] **Step 5: Tailwindテーマとアニメーションユーティリティ(src/styles/global.css)を作成**

```css
@import "tailwindcss";

@theme {
  --font-display: "Poiret One", cursive;
  --font-heading: "Cormorant Garamond", serif;
  --font-body: "Josefin Sans", sans-serif;

  --color-charcoal-950: #1C1917;
  --color-charcoal-900: #292524;
  --color-charcoal-800: #3B3330;
  --color-cream-50: #FAFAF9;
  --color-warmgray-400: #A8A29E;
  --color-gold-400: #CA8A04;
  --color-gold-600: #A16207;
}

@layer base {
  body {
    background-color: var(--color-charcoal-950);
    color: var(--color-cream-50);
    font-family: var(--font-body);
  }

  h1, h2, h3 {
    font-family: var(--font-heading);
  }
}

/* Scroll reveal utilities. Default state = visible, so no-JS environments
   always show content. Only elements inside `.js` (added by BaseLayout's
   script) get the hidden-until-revealed treatment. */

.gold-line {
  stroke-dashoffset: 0;
}

.js .gold-line {
  stroke-dasharray: 100;
  stroke-dashoffset: 100;
  transition: stroke-dashoffset 1.2s ease-out;
}

.js .gold-line.is-visible {
  stroke-dashoffset: 0;
}

.gallery-item {
  opacity: 1;
  transform: none;
}

.js .gallery-item {
  opacity: 0;
  transform: translateY(1rem);
  transition: opacity 0.6s ease-out, transform 0.6s ease-out;
}

.js .gallery-item.is-visible {
  opacity: 1;
  transform: translateY(0);
}

@media (prefers-reduced-motion: reduce) {
  .js .gold-line,
  .js .gallery-item {
    opacity: 1;
    transform: none;
    stroke-dashoffset: 0;
    transition: none;
  }
}
```

- [ ] **Step 6: 仮の src/pages/index.astro を作成**

```astro
---
import '../styles/global.css';
---

<!doctype html>
<html lang="ja">
  <head>
    <meta charset="UTF-8" />
    <title>Bar NOCTURNE</title>
  </head>
  <body class="bg-charcoal-950 text-cream-50 font-body">
    <h1 class="font-display">Bar NOCTURNE</h1>
  </body>
</html>
```

- [ ] **Step 7: 依存関係をインストール**

Run: `cd "/Users/bigketchup/Documents/Web制作/bar-nocturne" && npm install`
Expected: `node_modules/` が作成され、エラーなく完了する

- [ ] **Step 8: ビルドして仮ページの内容を確認**

Run: `cd "/Users/bigketchup/Documents/Web制作/bar-nocturne" && npm run build && grep -o "Bar NOCTURNE" dist/index.html | head -1`
Expected: `Bar NOCTURNE` が出力される(exit code 0)

- [ ] **Step 9: コミット**

```bash
cd "/Users/bigketchup/Documents/Web制作/bar-nocturne"
git add package.json package-lock.json astro.config.mjs tsconfig.json .gitignore src/styles/global.css src/pages/index.astro
git commit -m "chore: scaffold Astro + Tailwind project with theme tokens and reveal utilities"
```

---

### Task 2: BaseLayout・Header・Footer(サイト共通枠)

**Files:**
- Create: `src/layouts/BaseLayout.astro`
- Create: `src/components/Header.astro`
- Create: `src/components/Footer.astro`
- Modify: `src/pages/index.astro`(仮ページを `BaseLayout` を使った構成に置き換え)

**Interfaces:**
- Consumes: Task 1のTailwindテーマトークン(`bg-charcoal-950`, `text-cream-50`, `font-display` など)、`.gold-line`/`.gallery-item`/`[data-reveal]` の仕組み
- Produces: `BaseLayout` コンポーネント — Props `{ title: string; description?: string }`。`<slot />` に本文セクションを流し込む。ページ末尾で `document.documentElement` に `js` クラスを付与し、`[data-reveal]` 要素を対象にした共通の `IntersectionObserver` をセットアップする(`prefers-reduced-motion: reduce` の場合はセットアップをスキップする)。
- Produces: ナビ用アンカーID一覧(以降のセクションが `id` として使用): `#concept`, `#gallery`, `#access`
- Produces: 架空店舗の共通データ — 住所「東京都渋谷区円山町7-3 サンライズビル B1F」、電話番号「03-1234-5678」、営業時間「19:00 - 26:00(L.O. 25:30)」、定休日「日曜定休」(Task 6でも同じ値を使用する)

- [ ] **Step 1: src/layouts/BaseLayout.astro を作成**

```astro
---
import '../styles/global.css';
import Header from '../components/Header.astro';
import Footer from '../components/Footer.astro';

interface Props {
  title: string;
  description?: string;
}

const {
  title,
  description = '夜に溶ける、大人のジャズバー。Bar NOCTURNEは、上質な酒とジャズが響く、静かな隠れ家バーです。',
} = Astro.props;
---

<!doctype html>
<html lang="ja">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>{title} | Bar NOCTURNE</title>
    <meta name="description" content={description} />
    <link rel="preconnect" href="https://fonts.googleapis.com" />
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
    <link
      href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:wght@400;500;600;700&family=Josefin+Sans:wght@300;400;500;600&family=Poiret+One&display=swap"
      rel="stylesheet"
    />
  </head>
  <body class="bg-charcoal-950 text-cream-50 font-body">
    <Header />
    <main>
      <slot />
    </main>
    <Footer />

    <script>
      document.documentElement.classList.add('js');

      const prefersReducedMotion = window.matchMedia('(prefers-reduced-motion: reduce)').matches;

      if (!prefersReducedMotion) {
        const revealElements = document.querySelectorAll('[data-reveal]');
        const observer = new IntersectionObserver(
          (entries) => {
            entries.forEach((entry) => {
              if (entry.isIntersecting) {
                entry.target.classList.add('is-visible');
                observer.unobserve(entry.target);
              }
            });
          },
          { threshold: 0.3 }
        );
        revealElements.forEach((el) => observer.observe(el));
      }
    </script>
  </body>
</html>
```

- [ ] **Step 2: src/components/Header.astro を作成**

```astro
---
const navItems = [
  { href: '#concept', label: 'コンセプト' },
  { href: '#gallery', label: 'ギャラリー' },
  { href: '#access', label: 'アクセス' },
];
---

<header
  id="site-header"
  class="fixed inset-x-0 top-0 z-30 border-b border-transparent transition-colors duration-300"
>
  <div class="max-w-6xl mx-auto px-4 sm:px-6 py-4 flex items-center justify-between">
    <a href="#" class="font-display text-xl sm:text-2xl tracking-[0.15em] text-cream-50">
      NOCTURNE
    </a>
    <nav class="hidden sm:flex gap-x-8 text-sm tracking-widest text-warmgray-400">
      {navItems.map((item) => (
        <a href={item.href} class="hover:text-gold-400 transition-colors">{item.label}</a>
      ))}
    </nav>
  </div>
  <nav class="sm:hidden flex justify-center gap-x-6 text-xs tracking-widest text-warmgray-400 pb-3">
    {navItems.map((item) => (
      <a href={item.href} class="hover:text-gold-400 transition-colors">{item.label}</a>
    ))}
  </nav>
</header>

<script>
  const header = document.getElementById('site-header');

  if (header) {
    const updateHeaderState = () => {
      if (window.scrollY > 40) {
        header.classList.add('bg-charcoal-950/85', 'backdrop-blur-sm', 'border-gold-600/20');
      } else {
        header.classList.remove('bg-charcoal-950/85', 'backdrop-blur-sm', 'border-gold-600/20');
      }
    };
    updateHeaderState();
    window.addEventListener('scroll', updateHeaderState, { passive: true });
  }
</script>
```

- [ ] **Step 3: src/components/Footer.astro を作成**

```astro
---
const navItems = [
  { href: '#concept', label: 'コンセプト' },
  { href: '#gallery', label: 'ギャラリー' },
  { href: '#access', label: 'アクセス' },
];
---

<footer class="border-t border-gold-600/10 bg-charcoal-900 text-warmgray-400">
  <div class="max-w-6xl mx-auto px-4 sm:px-6 py-12 grid gap-8 sm:grid-cols-3 text-center sm:text-left">
    <div>
      <p class="font-display text-2xl text-cream-50 tracking-[0.15em]">NOCTURNE</p>
      <p class="mt-2 text-sm">夜に溶ける、大人のジャズバー。</p>
    </div>
    <div class="text-sm space-y-1">
      <p>東京都渋谷区円山町7-3 サンライズビル B1F</p>
      <p>19:00 - 26:00（L.O. 25:30）／ 日曜定休</p>
      <p>TEL: 03-1234-5678</p>
    </div>
    <nav class="flex flex-col gap-1 text-sm items-center sm:items-start">
      {navItems.map((item) => (
        <a href={item.href} class="hover:text-gold-400 transition-colors">{item.label}</a>
      ))}
    </nav>
  </div>
  <p class="text-center text-xs text-warmgray-400/60 pb-6">&copy; {new Date().getFullYear()} Bar NOCTURNE</p>
</footer>
```

- [ ] **Step 4: src/pages/index.astro を BaseLayout 経由の構成に置き換え**

```astro
---
import BaseLayout from '../layouts/BaseLayout.astro';
---

<BaseLayout title="トップ">
  <p class="max-w-3xl mx-auto px-4 py-32 text-center text-warmgray-400">コンテンツは後続タスクで追加します。</p>
</BaseLayout>
```

- [ ] **Step 5: ビルドしてヘッダー・フッターの内容を確認**

Run: `cd "/Users/bigketchup/Documents/Web制作/bar-nocturne" && npm run build && grep -c "円山町" dist/index.html && grep -c "03-1234-5678" dist/index.html`
Expected: 両方とも `1` 以上の件数が出力される(住所・電話番号がフッターに描画されている)

- [ ] **Step 6: コミット**

```bash
cd "/Users/bigketchup/Documents/Web制作/bar-nocturne"
git add src/layouts/BaseLayout.astro src/components/Header.astro src/components/Footer.astro src/pages/index.astro
git commit -m "feat: add site chrome (BaseLayout, Header, Footer) with reveal script and dummy store info"
```

---

### Task 3: Heroセクション(パララックス)

**Files:**
- Create: `src/components/Hero.astro`
- Modify: `src/pages/index.astro`(Heroを組み込む)

**Interfaces:**
- Consumes: Task 1のテーマトークン、Task 2の `BaseLayout`
- Produces: `Hero` コンポーネント(props無し、`<section>` ルート要素、ページ最上部・`id` なし)

- [ ] **Step 1: src/components/Hero.astro を作成**

```astro
<section class="relative min-h-svh w-full overflow-hidden flex items-center justify-center">
  <img
    data-parallax
    src="https://images.unsplash.com/photo-1713973724182-0fe31a59b445?w=1920&q=80&auto=format&fit=crop"
    alt="淡い光に照らされた、ボトルが並ぶバーカウンター"
    class="absolute inset-0 -top-[10%] h-[120%] w-full object-cover will-change-transform"
  />
  <div class="absolute inset-0 bg-gradient-to-b from-charcoal-950/70 via-charcoal-950/50 to-charcoal-950"></div>
  <div class="relative px-6 text-center">
    <p class="font-display text-5xl sm:text-7xl tracking-[0.15em] text-cream-50">NOCTURNE</p>
    <p class="mt-6 font-heading text-lg sm:text-2xl text-gold-400">夜に溶ける、大人のジャズバー。</p>
  </div>
</section>

<script>
  const heroImage = document.querySelector<HTMLElement>('[data-parallax]');
  const prefersReducedMotion = window.matchMedia('(prefers-reduced-motion: reduce)').matches;

  if (heroImage && !prefersReducedMotion) {
    let ticking = false;
    const updateParallax = () => {
      const offset = window.scrollY * 0.3;
      heroImage.style.transform = `translate3d(0, ${offset}px, 0)`;
      ticking = false;
    };
    window.addEventListener(
      'scroll',
      () => {
        if (!ticking) {
          window.requestAnimationFrame(updateParallax);
          ticking = true;
        }
      },
      { passive: true }
    );
  }
</script>
```

- [ ] **Step 2: src/pages/index.astro に Hero を組み込む**

```astro
---
import BaseLayout from '../layouts/BaseLayout.astro';
import Hero from '../components/Hero.astro';
---

<BaseLayout title="トップ">
  <Hero />
</BaseLayout>
```

- [ ] **Step 3: ビルドしてHeroの内容を確認**

Run: `cd "/Users/bigketchup/Documents/Web制作/bar-nocturne" && npm run build && grep -c "夜に溶ける、大人のジャズバー。" dist/index.html && grep -c "photo-1713973724182-0fe31a59b445" dist/index.html`
Expected: 両方とも `1` 以上が出力される

- [ ] **Step 4: コミット**

```bash
cd "/Users/bigketchup/Documents/Web制作/bar-nocturne"
git add src/components/Hero.astro src/pages/index.astro
git commit -m "feat: add Hero section with scroll parallax background"
```

---

### Task 4: Conceptセクション(ゴールド罫線アニメーション)

**Files:**
- Create: `src/components/Concept.astro`
- Modify: `src/pages/index.astro`(Conceptを組み込む)

**Interfaces:**
- Consumes: Task 1の `.gold-line` / `[data-reveal]` の仕組み、Task 2の共通IntersectionObserverスクリプト
- Produces: `Concept` コンポーネント(props無し、`id="concept"` を持つ `<section>`)

- [ ] **Step 1: src/components/Concept.astro を作成**

```astro
<section id="concept" class="scroll-mt-24 max-w-3xl mx-auto px-4 sm:px-6 py-20 sm:py-28 text-center">
  <h2 class="font-heading text-3xl sm:text-4xl text-gold-400">Concept</h2>

  <svg
    class="mx-auto my-8 w-40 sm:w-56"
    viewBox="0 0 200 20"
    fill="none"
    xmlns="http://www.w3.org/2000/svg"
    aria-hidden="true"
  >
    <path
      class="gold-line"
      data-reveal
      pathLength="100"
      d="M0 10 H200"
      stroke="#CA8A04"
      stroke-width="1.5"
    />
    <path d="M100 3 L107 10 L100 17 L93 10 Z" fill="#CA8A04" />
  </svg>

  <p class="font-body text-sm sm:text-base leading-loose text-warmgray-400">
    静かな路地の奥、グラスの氷が触れる音とピアノトリオの旋律だけが響く店。多くを語らず、良質な酒と音楽で夜を満たす——それがBar
    NOCTURNEの流儀です。照明を落とした店内では、日常の喧騒から離れ、隣り合う誰かとの静かな会話も、ひとり静かにグラスを傾ける時間も、同じように大切にされています。
  </p>
</section>
```

- [ ] **Step 2: src/pages/index.astro に Concept を組み込む**

```astro
---
import BaseLayout from '../layouts/BaseLayout.astro';
import Hero from '../components/Hero.astro';
import Concept from '../components/Concept.astro';
---

<BaseLayout title="トップ">
  <Hero />
  <Concept />
</BaseLayout>
```

- [ ] **Step 3: ビルドしてConceptの内容を確認**

Run: `cd "/Users/bigketchup/Documents/Web制作/bar-nocturne" && npm run build && grep -c 'id="concept"' dist/index.html && grep -c "ピアノトリオ" dist/index.html`
Expected: 両方とも `1` が出力される

- [ ] **Step 4: コミット**

```bash
cd "/Users/bigketchup/Documents/Web制作/bar-nocturne"
git add src/components/Concept.astro src/pages/index.astro
git commit -m "feat: add Concept section with animated gold divider line"
```

---

### Task 5: ギャラリーデータとGalleryセクション(スクロールリベール)

**Files:**
- Create: `src/data/gallery.ts`
- Create: `src/components/Gallery.astro`
- Modify: `src/pages/index.astro`(Galleryを組み込む)

**Interfaces:**
- Consumes: Task 1の `.gallery-item` / `[data-reveal]` の仕組み、Task 2の共通IntersectionObserverスクリプト
- Produces: `GalleryPhoto { src: string; alt: string }`, `galleryPhotos: GalleryPhoto[]`(5件、Global Constraintsに記載のUnsplash URLを使用)
- Produces: `Gallery` コンポーネント(props無し、`id="gallery"` を持つ `<section>`)

- [ ] **Step 1: src/data/gallery.ts を作成**

```typescript
export interface GalleryPhoto {
  src: string;
  alt: string;
}

export const galleryPhotos: GalleryPhoto[] = [
  {
    src: 'https://images.unsplash.com/photo-1779551253007-428ee3108953?w=1200&q=80&auto=format&fit=crop',
    alt: '間接照明が灯る、静かな店内の様子',
  },
  {
    src: 'https://images.unsplash.com/photo-1641185867887-e8a0c79214b9?w=1200&q=80&auto=format&fit=crop',
    alt: '薄暗いステージでサックスを奏でる演奏者',
  },
  {
    src: 'https://images.unsplash.com/photo-1514359652734-6205dd477a1e?w=1200&q=80&auto=format&fit=crop',
    alt: 'カウンターに置かれたカクテルグラス',
  },
  {
    src: 'https://images.unsplash.com/photo-1733576966611-bb7a28dae5ad?w=1200&q=80&auto=format&fit=crop',
    alt: '暗闇に浮かび上がるピアノの鍵盤',
  },
  {
    src: 'https://images.unsplash.com/photo-1760160741459-6c69336c5230?w=1200&q=80&auto=format&fit=crop',
    alt: '黒い背景に佇むウッドベース',
  },
];
```

- [ ] **Step 2: src/components/Gallery.astro を作成**

```astro
---
import { galleryPhotos } from '../data/gallery';
---

<section id="gallery" class="scroll-mt-24 py-20 sm:py-28">
  <div class="max-w-6xl mx-auto px-4 sm:px-6">
    <h2 class="font-heading text-3xl sm:text-4xl text-gold-400 text-center">Gallery</h2>
    <div class="mt-12 grid grid-cols-2 sm:grid-cols-3 gap-3 sm:gap-4">
      {galleryPhotos.map((photo) => (
        <div class="gallery-item aspect-[4/5] overflow-hidden rounded-sm" data-reveal>
          <img
            src={photo.src}
            alt={photo.alt}
            loading="lazy"
            width="600"
            height="750"
            class="h-full w-full object-cover"
          />
        </div>
      ))}
    </div>
  </div>
</section>
```

- [ ] **Step 3: src/pages/index.astro に Gallery を組み込む**

```astro
---
import BaseLayout from '../layouts/BaseLayout.astro';
import Hero from '../components/Hero.astro';
import Concept from '../components/Concept.astro';
import Gallery from '../components/Gallery.astro';
---

<BaseLayout title="トップ">
  <Hero />
  <Concept />
  <Gallery />
</BaseLayout>
```

- [ ] **Step 4: ビルドしてギャラリーの内容を確認**

Run: `cd "/Users/bigketchup/Documents/Web制作/bar-nocturne" && npm run build && grep -c 'id="gallery"' dist/index.html && grep -c "photo-1760160741459-6c69336c5230" dist/index.html && grep -o 'class="gallery-item' dist/index.html | wc -l`
Expected: 1つ目・2つ目は `1`、3つ目(ギャラリー枚数)は `5`

- [ ] **Step 5: コミット**

```bash
cd "/Users/bigketchup/Documents/Web制作/bar-nocturne"
git add src/data/gallery.ts src/components/Gallery.astro src/pages/index.astro
git commit -m "feat: add gallery data and Gallery section with scroll reveal"
```

---

### Task 6: Accessセクション

**Files:**
- Create: `src/components/Access.astro`
- Modify: `src/pages/index.astro`(Accessを組み込み、最終構成にする)

**Interfaces:**
- Consumes: Task 1〜5のセクションコンポーネント(`Hero`, `Concept`, `Gallery`)、Task 2で定義した架空店舗データ(住所・電話番号・営業時間・定休日)
- Produces: `Access` コンポーネント(props無し、`id="access"` を持つ `<section>`)。これで `src/pages/index.astro` は最終構成になる。

- [ ] **Step 1: src/components/Access.astro を作成**

```astro
<section id="access" class="scroll-mt-24 bg-charcoal-900 py-20 sm:py-28">
  <div class="max-w-3xl mx-auto px-4 sm:px-6 text-center">
    <h2 class="font-heading text-3xl sm:text-4xl text-gold-400">Access</h2>
    <dl class="mt-10 space-y-4 text-sm sm:text-base text-warmgray-400">
      <div>
        <dt class="text-gold-400/80 tracking-widest text-xs uppercase">Address</dt>
        <dd class="mt-1">東京都渋谷区円山町7-3 サンライズビル B1F</dd>
      </div>
      <div>
        <dt class="text-gold-400/80 tracking-widest text-xs uppercase">Access</dt>
        <dd class="mt-1">渋谷駅より徒歩8分</dd>
      </div>
      <div>
        <dt class="text-gold-400/80 tracking-widest text-xs uppercase">Open</dt>
        <dd class="mt-1">19:00 - 26:00（L.O. 25:30）</dd>
      </div>
      <div>
        <dt class="text-gold-400/80 tracking-widest text-xs uppercase">Closed</dt>
        <dd class="mt-1">日曜定休</dd>
      </div>
      <div>
        <dt class="text-gold-400/80 tracking-widest text-xs uppercase">Tel</dt>
        <dd class="mt-1">03-1234-5678</dd>
      </div>
    </dl>
  </div>
</section>
```

- [ ] **Step 2: src/pages/index.astro を最終構成にする**

```astro
---
import BaseLayout from '../layouts/BaseLayout.astro';
import Hero from '../components/Hero.astro';
import Concept from '../components/Concept.astro';
import Gallery from '../components/Gallery.astro';
import Access from '../components/Access.astro';
---

<BaseLayout title="トップ">
  <Hero />
  <Concept />
  <Gallery />
  <Access />
</BaseLayout>
```

- [ ] **Step 3: ビルドしてAccessの内容を確認**

Run: `cd "/Users/bigketchup/Documents/Web制作/bar-nocturne" && npm run build && grep -c 'id="access"' dist/index.html && grep -c "渋谷駅より徒歩8分" dist/index.html`
Expected: 両方とも `1` が出力される

- [ ] **Step 4: コミット**

```bash
cd "/Users/bigketchup/Documents/Web制作/bar-nocturne"
git add src/components/Access.astro src/pages/index.astro
git commit -m "feat: add Access section and complete single-page composition"
```

---

### Task 7: 最終組み立て確認・レスポンシブ/アクセシビリティ検証

**Files:**
- (変更なし。既存の全ファイルに対する検証のみ)

**Interfaces:**
- Consumes: Task 1〜6で完成した全セクション構成

- [ ] **Step 1: 全セクションのIDが揃っていることを確認**

Run: `cd "/Users/bigketchup/Documents/Web制作/bar-nocturne" && for id in concept gallery access; do echo -n "$id: "; grep -c "id=\"$id\"" dist/index.html; done`
Expected: 3行すべてで `1` が出力される(ヘッダーのアンカーリンク先を含む全セクションが存在することの確認)

- [ ] **Step 2: 開発サーバーで表示・アニメーション・レスポンシブを確認**

Run: `cd "/Users/bigketchup/Documents/Web制作/bar-nocturne" && npm run dev &`

その後ブラウザで `http://localhost:4321/` を開き、以下を目視確認する:
- デスクトップ幅・モバイル幅(375px程度)・タブレット幅(768px)の3パターンでHero〜Accessまで崩れずに表示される
- ヘッダーのナビリンク(コンセプト/ギャラリー/アクセス)をクリックし、対応するセクションへスクロールする(ヘッダーに隠れず見出しが見える位置に着地する)
- ページを40px以上スクロールすると、ヘッダーの背景が透明→半透明+ぼかしに変化する
- ヒーロー背景画像がスクロールに応じて緩やかに動く(パララックス)
- コンセプトセクションにスクロールすると、ゴールドの罫線が左から右へ描画されるアニメーションが再生される
- ギャラリーの各画像がスクロールに応じてフェードイン+わずかに上方向へスライドしながら表示される

確認後、開発サーバーを停止する: `kill %1`

- [ ] **Step 3: prefers-reduced-motion 有効時の挙動を確認**

Chrome DevToolsの「More tools > Rendering > Emulate CSS media feature prefers-reduced-motion: reduce」を有効にした状態で `http://localhost:4321/` を再読み込みし、以下を確認する:
- ゴールドの罫線が最初から描画済みの状態で表示される(アニメーションしない)
- ギャラリー画像が最初から表示された状態になる(フェードインしない)
- ヒーロー背景のパララックスが動作しない(静止した背景として表示される)

- [ ] **Step 4: JavaScript無効時のフォールバックを確認**

Chrome DevToolsの「More tools > Rendering」または `chrome://settings/content/javascript` でJavaScriptを無効化した状態で `http://localhost:4321/` を再読み込みし、以下を確認する:
- ゴールドの罫線・ギャラリー画像がいずれも最初から表示された状態になっている(`.js` クラスが付与されないため `.gold-line` / `.gallery-item` のデフォルト表示状態がそのまま適用される)

確認後、JavaScriptを再度有効化する。

- [ ] **Step 5: ダーク背景上のテキストコントラストを確認**

`preview_inspect` 等でメインテキスト(`text-cream-50` / `text-warmgray-400`)と背景(`bg-charcoal-950` / `bg-charcoal-900`)のコントラスト比を確認し、本文で4.5:1以上、見出し等の大きな文字で3:1以上を満たしていることを確認する。

Expected: `#FAFAF9` on `#1C1917` および `#A8A29E` on `#1C1917`/`#292524` はいずれも4.5:1を上回る(WCAG AA準拠)
