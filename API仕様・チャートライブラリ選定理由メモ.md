- [RESAS API仕様](https://opendata.resas-portal.go.jp/docs/api/v1/index.html)

## チャートライブラリ選定理由メモ

- 参考記事：[令和6年にJavaScriptなチャートライブラリをReact念頭に置いて総ざらい](https://qiita.com/killerbee/items/c3f6000d7763ba70d94a)

### 選定基準


- チャート自体の汎用性（チャートの種類の多さなど）
- ドキュメントなどのサポート
- ライブラリファイルの重さ
- react 18 の対応
- GitHub のスター数
- 最終更新日
- アニメーションの実装が簡単か
- 実業務に活かせそうか


## 候補

- [Chart.js](https://www.chartjs.org/)
  - スタマイズできる範囲は多くないが、非常に簡単に実装出来る
  - 本体の機能はそこまで多くないが、プラグインを追加することができるっぽい
- [🌟採用🌟 Recharts](https://recharts.org/en-US/)
  - デフォルトである程度のアニメーションが組み込まれている
  - ドキュメントは豊富でサンプルコードも多いので実装は楽そうだが、細かい機能は意外に無かったりするらしい