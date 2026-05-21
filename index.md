# BalloonLink Mobile — プライバシーポリシー

最終更新日：2026年5月21日

---

## 1. はじめに

BalloonLink Mobile（以下「本アプリ」）は、熱気球競技のパイロットおよびクルーを支援するナビゲーションアプリです。本アプリの開発者は、ユーザーのプライバシーを尊重し、個人情報の適切な取り扱いに努めます。

---

## 2. 収集する情報

### 位置情報
- 本アプリはiPhoneの内蔵GPSを使用して、緯度・経度・高度・速度・進行方向を取得します。
- パイロットモードでは、フライト中に位置情報をリアルタイムでクラウドサーバー（Firebase）に送信します。
- クルーモードでは、位置情報をクラウドサーバーに送信し、気球の追跡ナビゲーションに使用します。
- 位置情報の取得はアプリ使用中のみ行います（バックグラウンドでの取得はパイロットモードのフライト中のみ）。

### フライトログ
- フライト中のGPS軌跡・高度・速度のデータをデバイス内（AsyncStorage）に保存します。
- フライトログはユーザー自身の操作でのみエクスポート・削除できます。

### 設定情報
- エリア選択・カラー設定などのアプリ設定はデバイス内にのみ保存されます。

---

## 3. 情報の使用目的

収集した情報は以下の目的にのみ使用します。

- パイロットの現在位置をクルーと共有するため
- クルーが気球の位置をリアルタイムで追跡するため
- フライト後の軌跡確認・ログエクスポートのため

---

## 4. 情報の共有

- 位置情報は、ユーザーが設定した「連携コード（shareCode）」を知る相手とのみ共有されます。
- 開発者は収集した情報を第三者に販売・提供しません。
- Firebase（Google LLC）のサービスを経由してデータが送受信されます。Googleのプライバシーポリシーは [https://policies.google.com/privacy](https://policies.google.com/privacy) をご参照ください。

---

## 5. データの保持と削除

- Firebase上のフライトデータは、毎日午前3時（JST）に自動クリーンアップされ、24時間以上経過したデータは自動的に削除されます。
- デバイス内のフライトログは、ユーザーが手動で削除するまで保持されます。
- アプリをアンインストールすることで、デバイス内のすべてのデータが削除されます。

---

## 6. セキュリティ

- 位置情報の送受信にはFirebaseのセキュリティルールを適用しています。
- 連携コードを知らない第三者は、データにアクセスできない設計になっています。

---

## 7. 子どものプライバシー

本アプリは13歳未満の子どもを対象としておらず、意図的に13歳未満から個人情報を収集することはありません。

---

## 8. お問い合わせ

プライバシーポリシーに関するご質問は、以下までご連絡ください。

**メールアドレス：** balloonlink.sarakoworks@gmail.com

---

---

# BalloonLink Mobile — Privacy Policy

Last updated: May 21, 2026

---

## 1. Introduction

BalloonLink Mobile (the "App") is a navigation support application for hot air balloon competition pilots and crews. The developer respects user privacy and is committed to handling personal information appropriately.

---

## 2. Information We Collect

### Location Information
- The App uses the iPhone's built-in GPS to obtain latitude, longitude, altitude, speed, and heading.
- In Pilot mode, location data is transmitted in real time to a cloud server (Firebase) during flights.
- In Crew mode, location data is sent to the cloud server and used for balloon tracking navigation.
- Location data is collected only while the App is in use (background collection occurs only during active Pilot mode flights).

### Flight Logs
- GPS track, altitude, and speed data recorded during flights are stored locally on the device (AsyncStorage).
- Flight logs can only be exported or deleted by the user.

### Settings
- App settings such as area selection and color preferences are stored only on the device.

---

## 3. How We Use Information

Collected information is used solely for the following purposes:

- Sharing the pilot's current position with the crew
- Enabling the crew to track the balloon's position in real time
- Reviewing flight tracks and exporting logs after a flight

---

## 4. Information Sharing

- Location data is shared only with those who know the user-configured "share code."
- The developer does not sell or provide collected information to third parties.
- Data is transmitted via Firebase (Google LLC). Please refer to Google's Privacy Policy at [https://policies.google.com/privacy](https://policies.google.com/privacy).

---

## 5. Data Retention and Deletion

- Flight data on Firebase is automatically cleaned up every day at 3:00 AM JST, and data older than 24 hours is automatically deleted.
- Flight logs on the device are retained until the user manually deletes them.
- Uninstalling the App removes all data stored on the device.

---

## 6. Security

- Firebase security rules are applied to all location data transmission.
- The system is designed so that third parties without the share code cannot access any data.

---

## 7. Children's Privacy

The App is not directed at children under the age of 13, and we do not knowingly collect personal information from children under 13.

---

## 8. Contact

For questions about this Privacy Policy, please contact us at:

**Email:** balloonlink.sarakoworks@gmail.com
