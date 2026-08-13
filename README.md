# security-app-practice

## 概要
COACHTECH 教材 Tutorial 10-6「Webセキュリティ ハンズオン」で作成した成果物である。
CSRF保護とXSS対策を備えたお問い合わせフォームを作成した。

## 使用技術
- PHP 8.x
- Laravel 10.x
- Docker
- Laravel Sail
- CSRF保護（`@csrf`）
- XSS対策（Bladeの自動エスケープ）

## 学んだこと
- `@csrf`を使い不正なフォーム送信を防ぐ方法を学んだ。
- Bladeの`{{ }}`を使い入力されたスクリプトを安全な文字として表示する方法を学んだ。
- バリデーションを使いフォームの入力内容を検査する方法を学んだ。

## 動作確認
1. `./vendor/bin/sail up -d`を実行する。
2. `http://localhost/contact`へアクセスする。
3. フォームへ入力して送信し、完了画面に入力内容が表示されることを確認する。