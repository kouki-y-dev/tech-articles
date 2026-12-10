---
title: "職務経歴書をGit管理したら最高の資産が手に入った話"
emoji: "👨‍💼"
type: "tech" # tech: 技術記事 / idea: アイデア
topics: ["転職", "職務経歴書", "git", "githubactions", "agentskills"]
published: true
---

## 初めに

現在、絶賛転職に勤しんでいるエンジニアです。年内に転職活動を終えたかったのですが叶わなさそうで泣いてます。
そんな訳で本日は職務経歴書の管理方法についてのお話です。

転職活動をした事がある人ならわかると思うのですが、職務経歴書の準備ってめちゃくちゃ大変ですよね？
これまでの仕事を全て整理して、文章に落とし込んで、面接を重ねる上でブラッシュアップして…とやる事が非常に多いです。
転職活動を始めようと思って最初の壁としてぶち当たるのがこの職務経歴書だと思います。

今回はそんな職務経歴書をGit管理して4か月ほど運用した結果、**最高の資産**が手に入った話をしたいと思います。
ネタとしては何番煎じだって感じですがお付き合いください。

最終的な成果物としては以下のリポジトリが誕生しました。

https://github.com/kouki-y-dev/about-me

## 背景・モチベーション

私が転職活動を始めたのは2026年の6月頃です。
人生初めての転職活動だったので、当然、職務経歴書も0から用意する必要がありました。

当時は某エージェントを利用していたのですが、その際に**Excelのテンプレート**を頂いたのでそれを基に書き始めました。
ですが、今思うとこの選択は失敗だったなと感じました。

当時を振り返ってみて、課題に感じていたことをまとめます。

### Excelにまとめるという行為がただただ苦痛

もう読んで字の如くです。
自分はExcelについては中学時代からずっと使っているので練度はかなり高いと思うのですが、それでも辛かったです。

そもそもですが、表計算ソフトでドキュメントを管理するなという話ですよね。
フォーマットの崩れとかも起きやすいですし、操作性も非常に悪くストレスが凄かったのを覚えています。

エンジニアがドキュメントを管理するのであれば、やはりマークダウンで書くのがスマートですしやりやすいです。
まずは**シンプルなテキストデータで管理する体制を作りたい**と考えました。

### 継続的な更新・管理ができないしする気が起きない

これは実体験になるのですが、職務経歴書という物は1度作って終わりでは無く継続的に更新していく物だと考えています。
転職活動をしている上で毎回聞かれることが同じならそこを予め職務経歴書に補完しておくべきです。
他にも、転職活動が終わったとしても今後仕事をしていく上で定期的にキャリアを見直す物でもあると思います。

そんな大事な職務経歴書をExcelのような使い捨てる形式で作ってしまうのは非常に愚かだと振り返って思います。
また、継続的な管理をする上でGit管理はマストであるとも考えられます。

**Git管理に置きつつ、今後も無理なく継続的に更新する仕組みを作りたい**と考えました。

### AIのサポートが非常に受けにくい

今はどうかわかりませんが、当時のExcelは生成AIとの連携をネイティブにサポートしていませんでした。
こういったテックブログもそうですが、生成AIのサポート無しでドキュメントを書く事は勿体ない時代だと思います。

当時はですが、Geminiのチャットで文章を考えてそれを自分でコピペするというやり方を取っていました。
今思うと正気の沙汰じゃないやり方ですね。

**生成AIのサポートがネイティブに受けられる環境で執筆する**というのが今の時代に合っていると考えました。

### 1度作って終わりで何も残らなくなってしまう

これが個人的には最も勿体ないなと感じていた事です。
職務経歴書の用意ってどれだけ効率化をしたとしてもそれなりの時間がかかってしまう物です。

この職務経歴書を書き捨てる形式で用意してしまうと、せっかく時間をかけたのに何も残らなくなってしまいます。
せっかく時間をかけてアウトプットするのであれば、それも成果物としてアピールできるようにしてしまいたいと考えました。

**職務経歴書その物をポートフォリオとして資産化する仕組み**をこの際だから作ってしまって一生物にしてしまいたいと思いました。

## 作った物

そんな課題を解決するために用意した自分用プロダクトが先ほどのリポジトリです。

https://github.com/kouki-y-dev/about-me

職務経歴書を含む各種ドキュメントを全てマークダウンで管理する方針を採用しています。
Git管理ができ、継続的な保守が非常にしやすくなっています。
また、エディタもVS Codeで記載できるのでExcelの操作感からも解放されました。

このリポジトリでは、先ほど挙げた課題を解決するために以下の機能を提供しています。

- 職務経歴書のポートフォリオ公開機能
- CI/CDによる提出用PDF自動生成&Secretsでの個人情報の注入機能
- textlintによる自動文章チェック&Agent Skillでの校閲・添削

1つ1つ解説します。

### 職務経歴書のポートフォリオ公開機能

**このリポジトリで管理されているドキュメントは全てGitHub Pagesを通してホスティング**されています。

https://kouki-y-dev.github.io/about-me/

職務経歴書や履歴書は勿論、それ以外にも私自身のパーソナルデータやスキルについての詳細も公開中です。

この機能のおかげで、私について自己開示をする事がそのままエンジニアとしてのアウトプットになります。
今後のキャリアによってアウトプットしたい事が変わったとしても柔軟に変える事ができるのは非常に便利です。

職務経歴書を書くと自分のポートフォリオが育つというのが体験として非常に良く、職務経歴書の継続的な管理に繋がっていると感じています。

### CI/CDによる提出用PDF自動生成&Secretsでの個人情報の注入機能

1つ前のポートフォリオ機能を実装するに当たり、課題として感じていたことが次の2点です。

1. 職務経歴書と履歴書は本名等の個人情報を通常は書くが、それはさすがにポートフォリオに載せたくない。
2. それはそれとして企業側に個人情報込みのPDFを求められる事はあるが、個人情報の有無で二重管理はしたくない。

そんな課題を解決するために辿り着いたのが題目になっている機能です。
このリポジトリでは、**mainブランチへのpushを発火として専用スクリプトからPDFを生成するやり方**を採用しました。

全体像を図解するとこのような感じです。

```html-embed
<div class="flow-wrap">
  <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 880 452" role="img" aria-labelledby="flow-title flow-desc">
    <title id="flow-title">main ブランチへの push 後の自動処理フロー</title>
    <desc id="flow-desc">main ブランチへ push すると、マスク済みの Markdown は GitHub Pages で Web 公開され、同時に GitHub Actions が起動して GitHub Secrets の個人情報を注入した A4 PDF を生成し、個人用 Google Drive へ上書き保存します。</desc>

    <defs>
      <filter id="card-shadow" x="-6%" y="-6%" width="112%" height="118%">
        <feDropShadow dx="0" dy="2" stdDeviation="3" flood-color="#0f172a" flood-opacity="0.06" />
      </filter>

      <marker id="arrow-blue" viewBox="0 0 10 10" refX="8.5" refY="5" markerWidth="6.5" markerHeight="6.5" orient="auto-start-reverse">
        <path d="M 1 1.5 L 8.5 5 L 1 8.5 z" fill="#2563eb" />
      </marker>

      <marker id="arrow-green" viewBox="0 0 10 10" refX="8.5" refY="5" markerWidth="6.5" markerHeight="6.5" orient="auto-start-reverse">
        <path d="M 1 1.5 L 8.5 5 L 1 8.5 z" fill="#10b981" />
      </marker>

      <marker id="arrow-amber" viewBox="0 0 10 10" refX="8.5" refY="5" markerWidth="6.5" markerHeight="6.5" orient="auto-start-reverse">
        <path d="M 1 1.5 L 8.5 5 L 1 8.5 z" fill="#d97706" />
      </marker>

      <marker id="arrow-teal" viewBox="0 0 10 10" refX="8.5" refY="5" markerWidth="6.5" markerHeight="6.5" orient="auto-start-reverse">
        <path d="M 1 1.5 L 8.5 5 L 1 8.5 z" fill="#16a34a" />
      </marker>
    </defs>

    <!-- Canvas Background -->
    <rect x="1" y="1" width="878" height="450" rx="14" fill="#ffffff" stroke="#e2e8f0" stroke-width="1.5" />

    <!-- Header -->
    <text x="28" y="37" class="font-sans" font-size="16" font-weight="700" fill="#0f172a">main ブランチへの push 後の自動処理フロー</text>
    <text x="28" y="57" class="font-sans" font-size="11.5" fill="#64748b">Markdown を正本に「公開用 Web」と「個人情報入りの提出用 PDF」を一元管理</text>

    <!-- ROW 1: TRIGGER & GITHUB PAGES -->
    <g filter="url(#card-shadow)">
      <rect x="28" y="76" width="208" height="78" rx="10" fill="#f8fafc" stroke="#334155" stroke-width="1.8" />
    </g>
    <rect x="42" y="87" width="60" height="18" rx="9" fill="#1e293b" />
    <text x="72" y="99.5" text-anchor="middle" class="font-sans" font-size="9.5" font-weight="700" fill="#ffffff">TRIGGER</text>
    <text x="42" y="124" class="font-sans" font-size="13.5" font-weight="700" fill="#0f172a">main ブランチへ push</text>
    <text x="42" y="142" class="font-sans" font-size="10.5" fill="#475569">docs/resume.md 等（マスク済）</text>

    <line x1="236" y1="115" x2="296" y2="115" stroke="#10b981" stroke-width="2" marker-end="url(#arrow-green)" />
    <text x="266" y="106" text-anchor="middle" class="font-sans" font-size="10" font-weight="700" fill="#059669">Web 公開</text>

    <g filter="url(#card-shadow)">
      <rect x="300" y="76" width="552" height="78" rx="10" fill="#f0fdf4" stroke="#10b981" stroke-width="1.5" />
    </g>
    <rect x="316" y="88" width="110" height="20" rx="10" fill="#dcfce7" />
    <text x="371" y="101.5" text-anchor="middle" class="font-sans" font-size="10" font-weight="700" fill="#047857">公開ポートフォリオ</text>
    <text x="438" y="103" class="font-sans" font-size="14" font-weight="700" fill="#064e3b">GitHub Pages へ自動反映</text>
    <text x="316" y="135" class="font-sans" font-size="11.5" fill="#166534">個人情報はマスクされた状態のまま、安全な Web ポートフォリオとして自動更新</text>

    <!-- ROW 2: GITHUB ACTIONS & GOOGLE DRIVE -->
    <rect x="28" y="190" width="612" height="236" rx="12" fill="#f8fbff" stroke="#3b82f6" stroke-width="1.5" stroke-dasharray="6 4" />
    <rect x="228" y="179" width="228" height="22" rx="11" fill="#2563eb" />
    <text x="342" y="193.5" text-anchor="middle" class="font-sans" font-size="10.5" font-weight="700" fill="#ffffff">GitHub Actions (export-pdf.yml)</text>

    <line x1="132" y1="154" x2="132" y2="221" stroke="#2563eb" stroke-width="2" marker-end="url(#arrow-blue)" />
    <rect x="140" y="164" width="76" height="18" rx="4" fill="#eff6ff" />
    <text x="178" y="176.5" text-anchor="middle" class="font-sans" font-size="10" font-weight="700" fill="#2563eb">CI/CD 発火</text>

    <!-- STEP 1 -->
    <g filter="url(#card-shadow)">
      <rect x="44" y="226" width="176" height="102" rx="10" fill="#ffffff" stroke="#93c5fd" stroke-width="1.5" />
    </g>
    <rect x="56" y="237" width="52" height="18" rx="9" fill="#dbeafe" />
    <text x="82" y="249.5" text-anchor="middle" class="font-sans" font-size="9.5" font-weight="700" fill="#1d4ed8">STEP 1</text>
    <text x="56" y="274" class="font-sans" font-size="13" font-weight="700" fill="#0f172a">PDF 自動生成を開始</text>
    <text x="56" y="295" class="font-mono" font-size="10" fill="#2563eb">generate-pdf.mjs</text>
    <text x="56" y="314" class="font-sans" font-size="10.5" fill="#475569">対象の Markdown を読込</text>

    <line x1="220" y1="277" x2="243" y2="277" stroke="#2563eb" stroke-width="2" marker-end="url(#arrow-blue)" />

    <!-- STEP 2 -->
    <g filter="url(#card-shadow)">
      <rect x="246" y="226" width="176" height="102" rx="10" fill="#ffffff" stroke="#93c5fd" stroke-width="1.5" />
    </g>
    <rect x="258" y="237" width="52" height="18" rx="9" fill="#dbeafe" />
    <text x="284" y="249.5" text-anchor="middle" class="font-sans" font-size="9.5" font-weight="700" fill="#1d4ed8">STEP 2</text>
    <text x="258" y="274" class="font-sans" font-size="13" font-weight="700" fill="#0f172a">個人情報を自動置換</text>
    <text x="258" y="295" class="font-sans" font-size="10.5" fill="#b45309"><tspan class="font-mono" font-size="10">secret-*</tspan> タグを置換</text>
    <text x="258" y="314" class="font-sans" font-size="10.5" fill="#475569">本名・住所等を注入</text>

    <line x1="422" y1="277" x2="445" y2="277" stroke="#2563eb" stroke-width="2" marker-end="url(#arrow-blue)" />

    <!-- STEP 3 -->
    <g filter="url(#card-shadow)">
      <rect x="448" y="226" width="176" height="102" rx="10" fill="#ffffff" stroke="#93c5fd" stroke-width="1.5" />
    </g>
    <rect x="460" y="237" width="52" height="18" rx="9" fill="#dbeafe" />
    <text x="486" y="249.5" text-anchor="middle" class="font-sans" font-size="9.5" font-weight="700" fill="#1d4ed8">STEP 3</text>
    <text x="460" y="274" class="font-sans" font-size="13" font-weight="700" fill="#0f172a">A4 PDF を自動生成</text>
    <text x="460" y="295" class="font-mono" font-size="10" fill="#2563eb">HTML → Puppeteer</text>
    <text x="460" y="314" class="font-sans" font-size="10.5" fill="#475569">提出用 PDF を出力</text>

    <!-- GitHub Secrets -->
    <g filter="url(#card-shadow)">
      <rect x="212" y="362" width="244" height="50" rx="10" fill="#fffbeb" stroke="#d97706" stroke-width="1.5" />
    </g>
    <g transform="translate(226, 376)">
      <rect x="2" y="9" width="14" height="11" rx="2.5" fill="#d97706" />
      <path d="M5 9 V6 a4 4 0 0 1 8 0 v3" fill="none" stroke="#d97706" stroke-width="2" stroke-linecap="round" />
      <circle cx="9" cy="14.5" r="1.4" fill="#fffbeb" />
    </g>
    <text x="250" y="383" class="font-sans" font-size="12" font-weight="700" fill="#92400e">GitHub Secrets（事前保管）</text>
    <text x="250" y="401" class="font-sans" font-size="10" fill="#b45309">本名・住所・電話番号・経歴など</text>

    <line x1="334" y1="362" x2="334" y2="332" stroke="#d97706" stroke-width="1.8" stroke-dasharray="4 3" marker-end="url(#arrow-amber)" />
    <text x="344" y="350" class="font-sans" font-size="10" font-weight="700" fill="#b45309">環境変数で注入</text>

    <!-- Arrow -> Google Drive -->
    <line x1="624" y1="277" x2="680" y2="277" stroke="#16a34a" stroke-width="2" marker-end="url(#arrow-teal)" />
    <rect x="628" y="253" width="52" height="16" rx="4" fill="#ffffff" />
    <text x="654" y="264.5" text-anchor="middle" class="font-sans" font-size="9.5" font-weight="700" fill="#15803d">API 同期</text>

    <!-- STEP 4: Google Drive -->
    <g filter="url(#card-shadow)">
      <rect x="684" y="226" width="168" height="102" rx="10" fill="#ffffff" stroke="#16a34a" stroke-width="1.8" />
    </g>
    <rect x="696" y="237" width="52" height="18" rx="9" fill="#dcfce7" />
    <text x="722" y="249.5" text-anchor="middle" class="font-sans" font-size="9.5" font-weight="700" fill="#15803d">STEP 4</text>
    <text x="696" y="274" class="font-sans" font-size="13" font-weight="700" fill="#0f172a">Google Drive 保存</text>
    <text x="696" y="295" class="font-mono" font-size="10" fill="#15803d">upload-drive.mjs</text>
    <text x="696" y="314" class="font-sans" font-size="10.5" fill="#475569">既存 PDF を上書き保存</text>

    <line x1="768" y1="328" x2="768" y2="358" stroke="#16a34a" stroke-width="1.6" stroke-dasharray="3 3" marker-end="url(#arrow-teal)" />

    <rect x="684" y="362" width="168" height="50" rx="10" fill="#f0fdf4" stroke="#86efac" stroke-width="1.4" />
    <text x="768" y="383" text-anchor="middle" class="font-sans" font-size="11.5" font-weight="700" fill="#166534">提出用 PDF が常に最新</text>
    <text x="768" y="401" text-anchor="middle" class="font-sans" font-size="10" fill="#15803d">共有リンク変更不要</text>
  </svg>
</div>
<style>
  body {
    margin: 0;
  }
  .flow-wrap {
    width: 100%;
    max-width: 880px;
    margin: 0 auto;
  }
  .flow-wrap svg {
    display: block;
    width: 100%;
    height: auto;
  }
  .font-sans {
    font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", "Hiragino Kaku Gothic ProN", "Hiragino Sans", "Noto Sans JP", "Yu Gothic", Meiryo, sans-serif;
  }
  .font-mono {
    font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, "Liberation Mono", monospace;
  }
</style>
```

1つのマークダウンを正本として、ポートフォリオとPDFの自動生成が同時に走る仕組みです。
マークダウンの時点では個人情報はマスキングしておき、PDFを自動生成する際に専用スクリプトが動いてGitHub Secretsに保存してある個人情報を注入しています。

仕組みとしては、以下のようにspanタグで情報を囲っておいて、Secretsに登録があればその情報に置き換えています。

```html
私の名前は<span class="secret-name">非公開</span>です。
```

この機能のおかげで、企業側から個人情報込みのPDF提出が求められた際もすぐに提出できました。
もしもこれを二重管理していた場合、両方の内容がちゃんと一致しているかを確認する必要があって非常にストレスだったと思います。

個人的には**課題に対してかなり綺麗に回答を出せた**と感じており、最も気に入った機能です。

### textlintによる文章チェック&Agent Skillによる校閲・添削

マークダウンで管理する事によって、テキストエディタで編集ができるというメリットがあります。
これによってAIによる支援を受けやすくなりましたが、やはり本文はなるべく自力で考えて支援は添削程度に留めたいという思いがありました。
ただ、そのままAIにチャットで「添削してください」だと再現性が無いですし、かといって毎回添削の具体的な指針を示すのも面倒です。

そこで、このリポジトリでは**textlintで文章をチェックさせ、添削指示を Agent Skill化するやり方**を採用しました。

textlintとは、テキストファイル等の文章を予め決めたルールに沿って自動でチェックしてくれるツールです。
こちらをプロジェクトにインストールし、タスクランナーとして定義しておくことでAIが呼び出せるようにしています。

```sh
# docs/ 配下のマークダウンをチェック
npm run lint

# 自動修正可能なエラーを一括修正
npm run lint:fix
```

このtextlintを実行し、主張は変えないように指摘を修正するAgent Skillを定義しています。

````md
### ステップ 1: textlint による自動修正の実行
まずは `npm run lint:fix` を実行し、濁点分離の是正や機械的に修正可能な表記ゆれを一括修正します。

```bash
npm run lint:fix
```

### ステップ 2: 文章全体の精読と文脈チェック
対象ファイルを精読し、ルールベースの linter では検知しきれない以下のポイントをチェック・改善します。

- **誤字・脱字・スペルミス**:
  - 例: `Mixdコンテンツ` → `Mixedコンテンツ`、`VScode` → `VS Code`、変換ミスなど
- **重複表現・不自然な接続**:
  - 例: `〜と合わせて利用して利用しています` → `〜と合わせて利用しています`
- **読点や文章のつながり**:
  - 主語と述語のねじれ、不自然な助詞の係り受けの改善
- **ビジネス・技術文書としての適切な言葉遣い**:
  - 職務経歴書やポートフォリオとして洗練された、読み手に伝わりやすい表現へのブラッシュアップ

### ステップ 3: 修正の適用
修正対象のファイルを精密に変更します。

### ステップ 4: textlint による最終検証
再度 linter を実行し、textlint のエラーが 0 件であることを確認します。

```bash
npm run lint
```
````

運用としては、一通り自分で書き切った後その部分に対してこちらのAgent Skillを実行する流れです。
これにより、AIには再現性のある添削をして貰いつつ指示出しの効率化を実現しています。
自分は思うがままに文章を書き綴るだけで仕上がっていくので、非常に書きやすさを感じています。

1つ今後の展望としては、textlintのルールを職務経歴書用にかなり緩くしているのですが正直緩すぎるかなと感じています。
近々ルールを見直そうと考えています。

## 運用してみた経過

このリポジトリを今年の8月に構築して4か月ほど実際に転職活動しながら運用したのですが、非常に使用感が良くて気に入ってます。

まず、**一番の大きな変化としては職務経歴書を書く事が楽しくなりました。**
Excelで書いていた時代は苦痛でしか無かった事が、システム化するだけでここまで変わるのかと自分でも驚いています。

おかげで、定期的に**職務経歴書を更新する習慣が完全に身に付いた**と感じています。
これなら転職活動が終わったとしても継続できる気しかしないです。

定期的に職務経歴書を見直す癖がついたことにより、**自分のキャリアを意識する癖がついた**のも変化としてありました。
職務経歴書によって自分のやって来たことが可視化されると、自分に何が足りていないのかが自然と分かるようになります。
また、**普段の業務でもちゃんと職務経歴書に書けるような仕事をしよう**とも思えるようになりました。

ただ職務経歴書を書く事を効率化しようと思っただけのプロジェクトからここまで得られることがあるとは自分でも思いませんでした。
やって良かったとしみじみ思っています。

## 終わりに

私が手に入れた資産というのは、**職務経歴書を定期的に管理し、自分のキャリアを見直す習慣そのもの**です。
もちろん、今回のリポジトリやポートフォリオ自体も立派な資産ですが、それを定期的に見直すという習慣は今後のエンジニア人生で大きくプラスになったと感じてます。

ここで得た資産を武器にし、今後も転職活動を頑張りたいと思います。
それはそうとどなたか雇って頂けないですかね…😢。

ここまで読んで頂きありがとうございました～。
