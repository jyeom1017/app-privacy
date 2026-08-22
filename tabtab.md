---
title: 탭탭 가계부 (TapTap Ledger) — Privacy Policy
---

# 탭탭 가계부 (TapTap Ledger) 개인정보처리방침 / Privacy Policy

최종 수정 / Last updated: 2026-08-22 (v2 — Google 선택 로그인·클라우드 동기화·공유 장부 반영)

## 한국어

**탭탭 가계부 (TapTap Ledger)**(패키지명: `com.jyeom.tabtab`)은 개인 개발자가 제공하는 앱입니다.

### 1. 기본 원칙 — 로컬 우선, 로그인 선택

- 본 앱의 모든 핵심 기능(지출 기록·프리셋·월 요약)은 **로그인 없이 사용 가능**하며, 이 경우 지출 기록·프리셋 등 앱 데이터는 **기기 내부(로컬 데이터베이스)에만 저장되고 외부로 전송되지 않습니다.**
- Google 로그인은 기기 간 동기화·공유 장부를 원하는 사용자만 선택하는 **선택 기능**입니다.

### 2. Google 로그인 시 처리하는 정보 (선택)

Google 계정으로 로그인하면 다음 정보가 처리됩니다.

- **계정 정보**: Google 계정의 이메일 주소·이름·프로필 사진(URL). 인증 서비스(Google Firebase Authentication)에 계정 식별 목적으로 저장되며, 앱의 설정 화면에 표시하는 용도로만 사용합니다. 광고·마케팅에 사용하지 않습니다.
- **앱 데이터(지출 기록·프리셋)**: 로그인하면 프리셋 이름·금액, 지출 기록(항목 이름·금액·기록 시각)이 동기화·백업·복원을 위해 Google Cloud Firestore(서버 위치: 대한민국 서울 리전 asia-northeast3)에 전송·저장됩니다. 계좌·카드번호 등 금융 계정 정보는 수집하지 않으며, 저장되는 내용은 사용자가 직접 입력한 항목 이름과 금액뿐입니다.
- **공유 장부**: 초대 코드로 장부를 공유하면, 같은 장부에 참여한 멤버들이 그 장부의 지출 기록·프리셋(이름·금액·기록 시각)을 서로 볼 수 있습니다. 이메일·이름 등 계정 정보는 다른 멤버에게 공개되지 않습니다(멤버 표시는 비식별 내부 ID 축약형).

### 3. 광고 (Google AdMob)

본 앱은 Google AdMob 광고를 표시합니다. AdMob은 광고 제공을 위해 광고 ID 등 기기 정보를 수집할 수 있습니다. 자세한 내용: [Google 광고 정책](https://policies.google.com/technologies/ads) · [Google 파트너 정책](https://policies.google.com/technologies/partner-sites)

### 4. 보관 및 삭제

- **앱 내 계정 삭제**: 설정 → 계정 삭제에서 언제든 계정을 삭제할 수 있습니다. 삭제 시 Firebase 계정과 본인의 클라우드 데이터가 삭제됩니다(1인 장부는 데이터 전체 삭제, 공유 장부는 본인 탈퇴 — 다른 멤버의 데이터는 보존). 기기에 저장된 로컬 기록은 삭제되지 않고 유지됩니다.
- **웹 삭제 요청**: 앱을 삭제했거나 앱 접근이 어려운 경우 다음 페이지의 절차로 계정·데이터 삭제를 요청할 수 있습니다: [계정 및 데이터 삭제 요청](https://jyeom1017.github.io/app-privacy/tabtab-delete-account)
- 클라우드 데이터는 계정 삭제 시까지 보관되며, 삭제 요청 접수 시 30일 이내에 처리합니다.

### 5. 문의

- 이메일: jyeom1017@gmail.com

## English

**TapTap Ledger** (`com.jyeom.tabtab`) is provided by an individual developer.

### 1. Local-first, optional sign-in

- All core features (expense logging, presets, monthly summary) work **without any login**. In that case, app data (expense records and presets) is **stored only on your device and never transmitted.**
- Google Sign-In is an **optional** feature for users who want cross-device sync and shared ledgers.

### 2. Data processed when you sign in with Google (optional)

- **Account info**: your Google account email address, name, and profile photo (URL). Stored by Google Firebase Authentication for account identification and used only to display your account in the app's settings screen. Never used for ads or marketing.
- **App data (expense records and presets)**: when signed in, preset names/amounts and expense records (item name, amount, timestamp) are transmitted to and stored in Google Cloud Firestore (region: asia-northeast3, Seoul) for sync, backup, and restore. We do not collect bank or card account information; the only stored content is item names and amounts you enter yourself.
- **Shared ledgers**: if you share a ledger via an invite code, members of the same ledger can see that ledger's expense records and presets (names, amounts, timestamps). Your email or name is not exposed to other members (members are displayed as truncated non-identifying internal IDs).

### 3. Advertising (Google AdMob)

This app shows ads via Google AdMob, which may collect device information such as the advertising ID. See [Google's ad policies](https://policies.google.com/technologies/ads) and [how Google uses data from partner sites/apps](https://policies.google.com/technologies/partner-sites).

### 4. Retention and deletion

- **In-app account deletion**: you can delete your account anytime in Settings → Delete account. This deletes your Firebase account and your cloud data (a personal ledger is deleted entirely; for a shared ledger you leave it — other members' data is preserved). Local records on your device are kept.
- **Web deletion request**: if you have uninstalled the app or cannot access it, you can request account/data deletion via: [Account & Data Deletion](https://jyeom1017.github.io/app-privacy/tabtab-delete-account)
- Cloud data is retained until account deletion; deletion requests are processed within 30 days.

### 5. Contact

- Email: jyeom1017@gmail.com
