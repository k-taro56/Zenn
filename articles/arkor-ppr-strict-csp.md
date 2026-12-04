---
title: "Vercel 超え：Arkor は世界で唯一、Next.js の PPR でも Strict CSP に対応"
emoji: "🛡️"
type: "tech"
topics: ["nextjs", "csp", "javascript", "ppr", "arkor"]
published: true
publication_name: "romanark"
---

この記事は [Arkor Advent Calendar 2026](https://qiita.com/advent-calendar/2026/arkor) の 12 月 4 日の記事です。

Next.js の **PPR（Partial Prerendering）** は、ビルド時に生成したシェルを CDN から即座に返し、動的な部分をあとからストリーミングする仕組みです。Cache Components を有効（現在はデフォルトで有効）にした App Router では、これが標準の動作になります。

一方、XSS 対策の基本として推奨されているのが **[Strict CSP](https://web.dev/articles/strict-csp)**（nonce ＋ `'strict-dynamic'`）です。CSP の実装は、Vercel の[本番公開前チェックリスト](https://vercel.com/docs/production-checklist)でも Security の最初の項目に挙げられており、本番運用するサイトなら導入しておきたい対策です。ところが、Next.js の公式ドキュメントにはこう書かれています。

> Partial Prerendering (PPR) is incompatible with nonce-based CSP since static shell scripts won't have access to the nonce
>
> — [How to set a Content Security Policy (CSP) for your Next.js application](https://nextjs.org/docs/app/guides/content-security-policy)

つまりこれまでは、速さ（PPR）と安全性（Strict CSP）のどちらかを選ぶしかありませんでした。Arkor は、この二者択一を終わらせました。 Next.js の PPR を使ったまま Strict CSP に対応しているのは、世界で Arkor だけです。

[arkor.dev](https://www.arkor.dev/ja/) もダッシュボードも、この機能を有効にして運用しています。実は、Arkor を作った動機のひとつがこれでした。PPR をフルに活用しながら、Strict CSP も導入したかったのです。

https://www.arkor.dev/ja/hosting

## Strict CSP とは

CSP（Content Security Policy）は、ページが実行・読み込みしてよいリソースをブラウザーに伝える仕組みで、主に XSS 対策に使われます。ただ、ホスト名の許可リストや `'unsafe-inline'` に頼った CSP では、注入されたインラインスクリプトを防ぎきれません。

Strict CSP は、レスポンスごとに変わる nonce を使って「サーバーが書いたスクリプトだけ」を許可します。たとえば `Content-Security-Policy: script-src 'nonce-…' 'strict-dynamic'` と指定すると、ヘッダーと同じ `nonce` 属性を持つ `<script>` だけが実行されます。`'strict-dynamic'` を付ければ、そのスクリプトが読み込んだスクリプトも信頼されます。このとき CSP Level 3 対応のブラウザーは、ホストや `'self'` による許可を使わなくなります。

nonce はリクエストごとに予測できない値でなければ意味がありません。ここが PPR とぶつかります。

## なぜ PPR と両立しにくいのか

Next.js は、サーバーサイドレンダリングの際にリクエストの `Content-Security-Policy` ヘッダーから nonce を取り出し、スクリプトに付与します。ところが PPR のシェルはビルド時に生成されるため、その時点にはリクエストが存在しません。同じシェルを全員に配る以上、ビルド時に付けた nonce は全訪問者で共通の値になり、意味をなさなくなります。

公式に用意されている回避策は、`connection()` や `force-dynamic` で動的レンダリングに切り替えるか、実験的な SRI（`experimental.sri`）を使うかのどちらかです。前者を選ぶと、PPR そのものを諦めることになります。

### SRI では Strict CSP を導入できない

後者については、公式ドキュメントの説明に誤りがあります。Next.js の [CSP ガイド](https://nextjs.org/docs/app/guides/content-security-policy#subresource-integrity-experimental)は SRI を「nonce の代替」と位置づけ、静的生成を保ったまま Strict CSP を実現できると説明しています。Vercel の[ナレッジベース](https://vercel.com/kb/guide/application-authentication-on-vercel)も「厳格な CSP が必要なら SRI を使う」と案内しています。

しかし SRI（Subresource Integrity）は、`<script src>` で読み込む 外部 JavaScript ファイル に `integrity` 属性を付け、ファイルが改ざんされていないかをブラウザーに検証させる仕組みです。インラインスクリプトの実行を許可する仕組みではありません。

App Router のページには、RSC ペイロードを渡す `self.__next_f.push(…)` のインラインスクリプトが含まれます。`experimental.sri` を有効にしても、`integrity` が付くのは外部スクリプトだけで、これらのインラインスクリプトには何も付きません。そのため `'unsafe-inline'` を使わない CSP ではインラインスクリプトがすべてブロックされ、ページはハイドレーションされません（[vercel/next.js#95354](https://github.com/vercel/next.js/issues/95354)）。

インラインスクリプトを許可するには、nonce か、スクリプトごとのハッシュ（`'sha256-…'`）か、`'unsafe-inline'` が必要です。つまり SRI を使っても、「PPR のまま Strict CSP」は実現できません。

## ほかの選択肢の現状

| 選択肢 | nonce × キャッシュされた HTML・PPR |
| --- | --- |
| **Next.js 公式** | PPR は nonce ベースの CSP と非互換。動的レンダリングか、実験的な SRI を使う（[CSP ガイド](https://nextjs.org/docs/app/guides/content-security-policy)）。ただし SRI ではインラインスクリプトを許可できない |
| **Vercel** | 「PPR は非互換。厳格な CSP には SRI を」（[KB](https://vercel.com/kb/guide/application-authentication-on-vercel)）。ただし前述のとおり SRI では Strict CSP にならない。キャッシュ済み HTML に nonce を付けるには、ミドルウェアが自分自身を fetch して文書全体をバッファする（[KB](https://vercel.com/kb/guide/csp-nonces-with-cdn-cache)） |
| **OpenNext（Cloudflare）** | キャッシュインターセプトは PPR では動作しない（[Caching](https://opennext.js.org/cloudflare/caching)）。PPR / Cache Components 関連の issue が複数オープン（例: [#1369](https://github.com/opennextjs/opennextjs-cloudflare/issues/1369)） |
| **vinext** | Cache Components と PPR の機能自体が未完成（[README](https://github.com/cloudflare/vinext)）。キャッシュ済み HTML への nonce 付与は機能要望の段階（[#4409](https://github.com/cloudflare/vinext/issues/4409)） |

## Arkor の仕組み

Arkor では、App Router、Cache Components、PPR がそのまま動きます。プリレンダーされたシェルはエッジから送られ、動的な部分はアプリからストリーミングされます（[Next.js の対応状況](https://www.arkor.dev/ja/docs/getting-started/nextjs-support)）。

Arkor は発想を逆にしました。nonce を決めるのは Next.js ではなく、エッジです。シェルを返すのはエッジなので、シェルに nonce を付けられるのもエッジだけだからです。

```mermaid
sequenceDiagram
  autonumber
  participant B as ブラウザー
  participant E as Edge Worker
  participant S as シェル（KV / Cache API）
  participant A as App Worker

  B->>E: GET /products
  E->>E: nonce を発行（16 バイト、レスポンスごと）
  E->>S: シェルを取得（nonce なし）
  E-->>A: resume を依頼（CSP ヘッダーで nonce を渡す）
  Note over E,B: CSP ヘッダーに 'nonce-…' と 'strict-dynamic' を追加
  E-->>B: シェルをストリーミング（script に nonce を付与）
  A-->>E: 動的部分（Next.js が nonce を付与）
  E-->>B: そのまま続けてストリーミング
```

### nonce の発行

エッジが `crypto.getRandomValues` で 16 バイトの乱数を生成し、base64 にエンコードします。ビルド時の値を使い回すことはありません。nonce はシェルの最初の 1 バイトを送る前に決まるので、TTFB は伸びません。

### CSP ヘッダー

アプリが設定した CSP（`next.config` の `headers()` や `proxy.ts`）のうち、スクリプトを制御するディレクティブ（`script-src-elem`、`script-src`、`default-src` の優先順）に `'nonce-…'` を追加します。`'strict-dynamic'` を有効にしている場合は、同じディレクティブにそれも追加します。アプリが独自に nonce を入れていた場合は、エッジの値に置き換えます。

### シェル

HTMLRewriter でストリーミングしながら、すべての `<script>`、スクリプトを preload する `<link>`、すでに `nonce` 属性を持つ要素に nonce を付けます。シェルは React が flush し終えた完結した断片なので、タグがチャンクの境目をまたぐことはありません。シェル本体は KV や Cache API に nonce を含まない共通のバイト列として保存し、送り出す瞬間にだけ書き換えます。事前圧縮は使わず、書き換えたあとにエッジで圧縮します。

### resume（動的部分）

resume にはエッジは手を加えません。App Worker に resume を依頼するとき、リクエストの `Content-Security-Policy` ヘッダーを `script-src 'nonce-…'` に差し替え、Next.js 自身に自分のスクリプトへ nonce を付けてもらいます。エッジが一律に付けてしまうと、訪問者の入力が反映された `<script>` にまで nonce が付いてしまうからです。resume は届いた順に、そのままブラウザーへ流れます。

### 正直に書いておくこと

シェル側では、キャッシュされた HTML 内のスクリプトすべてに nonce を付けます。つまりシェルのスクリプトは 無条件に信頼していることになり、これは理想的ではありません。

ただし、シェルはビルド時や描画時に開発者のコードが出力したものです。訪問者の入力が入りうるのは resume のほうで、そちらは Next.js 自身が nonce を付けるので Strict CSP で守られます。有効にしない場合よりはずっと安全になる、というのが私たちの判断です。

### Report Only から Enforce へ

Report Only モードでは、既存の強制ポリシーはそのままに、nonce を追加した試行用のポリシーを `Content-Security-Policy-Report-Only` ヘッダーで送ります。ブロックされるリソースは増えず、違反だけが報告されます。問題がないことを確認できたら、Enforce に切り替えます。

## 設定方法

PPR のページでは、nonce を含まない CSP をふつうに書くだけです。どのルートが PPR として配信されるかは、[ビルドの中身を見る](https://www.arkor.dev/ja/docs/caching/build-inspector)で確認できます。`proxy.ts` で nonce を生成する必要はありません。

```ts:next.config.ts
async headers() {
  return [
    {
      source: '/(.*)',
      headers: [{ key: 'Content-Security-Policy', value: "script-src 'self'" }],
    },
  ];
}
```

nonce が追加されるのは、`script-src` などスクリプトを制御するディレクティブを含むポリシーだけです。完全に動的なページは、これまでどおり `proxy.ts` で nonce を生成してください。アプリの Worker が直接返す HTML には、エッジは手を加えません。

あとは、ダッシュボードのプロジェクトの **設定** で **CSP nonce** を有効にします。最初は **Report Only** を選び、必要に応じて **'strict-dynamic' を付ける** にもチェックを入れます。**エラー** 画面に違反が出なくなったら、**Enforce** に切り替えましょう（[changelog](https://www.arkor.dev/ja/changelog/2026-10-07-csp-report-only-and-violations)）。

![プロジェクト設定の CSP nonce。Report Only モードと 'strict-dynamic' を有効にした状態](/images/arkor-ppr-strict-csp/settings.png)

自分の Cloudflare アカウントにデプロイする場合は、[upwind](https://github.com/arkorlab/upwind) の `upwind.config.ts` に設定します。

```ts:upwind.config.ts
deploy: { cspNonce: { mode: 'report-only', strictDynamic: true } }
```
動作確認は、次の 2 つのコマンドで十分です。Arkor のエッジはブラウザーのページ遷移（`Sec-Fetch-Dest: document` と `Sec-Fetch-Mode: navigate`）にだけシェルを返すので、`curl` ではこの 2 つのヘッダーを付けてください。シェルが返ったかどうかは、`x-arkor-edge` ヘッダーが `shell` で始まるかで分かります（[レスポンスヘッダー](https://www.arkor.dev/ja/docs/caching/response-headers)）。`passthrough` になる場合は、[公開 API](https://www.arkor.dev/ja/docs/api/overview#diagnose-ppr-passthrough) でその条件を調べられます。

```bash
curl -sD - -o /dev/null -H 'Sec-Fetch-Dest: document' -H 'Sec-Fetch-Mode: navigate' \
  https://your-app.arkor.app/ | grep -i '^content-security-policy'
curl -s -H 'Sec-Fetch-Dest: document' -H 'Sec-Fetch-Mode: navigate' \
  https://your-app.arkor.app/ | grep -o '<script[^>]*nonce="[^"]*"' | head
```

`script-src` に `'nonce-…'`（有効にしていれば `'strict-dynamic'` も）が付き、実行するたびに値が変わり、シェルの `<script>` にも同じ nonce が付いていれば成功です。DevTools の Elements パネルは nonce の値を隠して表示するので、値は `curl` かページのソース表示で確認してください。

最後に Enforce に切り替え、Console に CSP 違反が出ず、ページが正常にハイドレートされれば完了です。違反はダッシュボードの **エラー** 画面にも表示されます。

![arkor.dev の DevTools。レスポンスヘッダーの Content-Security-Policy に nonce と 'strict-dynamic' が付き、Console には CSP 違反が出ていない](/images/arkor-ppr-strict-csp/devtools.png)

## まとめ

シェルのスクリプトを無条件に信頼する点は理想的ではありませんが、訪問者の入力が入りうる resume は Strict CSP で守られます。有効にしない場合と比べれば、安全性はずっと高くなります。しかも、シェルは nonce を含まないままキャッシュされ、ストリーミングも止まりません。

PPR の速さも、Strict CSP の安全性も、もう諦める必要はありません。それを実現しているのは、世界で Arkor だけです。

Arkor なら、GitHub のリポジトリから無料でデプロイできます（[クイックスタート](https://www.arkor.dev/ja/docs/getting-started/quickstart)）。Vercel からの移行手順は [Vercel から移行する](https://www.arkor.dev/ja/docs/getting-started/migrate-from-vercel)にまとめています。そのほかの機能は [Arkor ドキュメント](https://www.arkor.dev/ja/docs) をご覧ください。PPR と Strict CSP の両立を、ぜひ自分のアプリで試してみてください。

Arkor の OSS 版の upwind にスターをつけてくれると、励みになります。

https://github.com/arkorlab/upwind
