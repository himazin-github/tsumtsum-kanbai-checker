# ツムツム完売チェッカー

https://himazin-github.github.io/tsumtsum-kanbai-checker/

## 広告（忍者AdMax）の貼り方

1. 忍者ツールズのアカウントを作成し、忍者AdMaxに登録します。
2. 広告枠を追加します。種類は「インライン」のみを使い、全自動・オーバーレイ（追従）・インタースティシャル（全画面）は使いません。
   - PC用: 728×90
   - スマホ用: 320×50
   - サイト属性は「一般」にします。
3. 広告枠設定の「表示させない広告」で、アダルト・出会い等のR18系カテゴリを表示しない設定にします（R18除外は管理画面側の設定です）。
4. 発行されたPC/SP切替タグを、`index.html` 内の「★ ここに忍者AdMaxのタグを貼る ★」というコメントの直下にそのまま貼ります。貼る場所はこの1か所だけです。
5. 管理画面の「ads.txtを取得」で表示された内容を、`ads.txt` にそのまま貼り付けます。

2026-12-24に忍者AdMaxタグを貼り付け済みです。ads.txtは判明分（adm.shinobi.jp,234101,DIRECT）のみ入れてあり、全文が判明したら差し替えます。

## AdSenseへ切り替える場合

忍者AdMaxのタグを外し、`index.html` 末尾スクリプトの `ADSENSE_CLIENT_ID` と `ADSENSE_SLOT_ID` にIDを入れると、同じフッター固定枠にAdSenseが表示されます。R18等のカテゴリブロックはAdSense管理画面で設定してください。

## ファビコン

ユーザーが送った文字画像（「ツム完売」黄色文字・青地）です。`favicon.svg` は192×192 PNGを埋め込んだSVGで、PNG（32×32）とapple-touch-icon（180×180）は `index.html` / `privacy.html` のheadにdata URIで埋め込んであります。favicon.icoとPNG各サイズのファイルも生成済みですが、バイナリは現在のpush経路で送れないため未配置です。artifact側のファビコンは旧デザインのままなので、次回export時はこのファビコンを維持してください。

## アクセス解析

Cloudflare Web Analyticsのスニペットを `index.html` / `privacy.html` のheadに入れてあります（2026-12-24）。artifact側にも同じスニペットとプライバシーポリシー記載を入れてあるので、次回export時も維持してください。
