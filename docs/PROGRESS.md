## 2026-06-19 P2完了
- 完了: シェア画像(§E5 📤)・PWAアイコン(192/512px)・manifest.icons実ファイル化・workboxサイズ上限修正
- 決定: Web Share API非対応環境はPNGダウンロードにfallback
- 残課題: 新アプリ雛形ツール(tools/create_app.py)・railmap→@fillmap/core/generic乗せ替え

## 2026-06-19 地方ブロック遅延ロード完了
- 完了: 8ブロック分割スクリプト(tools/split_citymap_geojson.py)・MapView遅延ロード実装・全国地図描画確認
- 決定: 全国表示時はブロックが全部 viewport に入るので実質並列ロード。ズームイン時は差分のみ追加
- 残課題: W5振り返り年表・消滅自治体(プレミアム種)・packages/core旧ファイル手動削除

## 2026-06-19 振り返り年表完了
- 完了: YearTab.tsx(年別→都道府県別グループ/レベルドット/日付不明分類/空状態メッセージ)
- 決定: 3タブ目「📅 年表」として追加
- 残課題: 消滅自治体データ(プレミアム種)・packages/core旧ファイル手動削除

## 2026-06-19 色修正・年表月対応・広告除外
- 完了: LEVELS配色を色相分離(青/緑/黄/橙/赤)に変更/YearTab年→月二階層化/AdBanner+SettingsTab(広告除外コード入力)追加
- 決定: 外部送信なし原則の例外としてAdSense・Stripe決済リンクのみ許可(SPEC.md追記)。実IDは.env.example未設定のプレースホルダ
- 残課題: AdSense publisher ID/Stripe決済リンク/解除コードハッシュの実値設定
