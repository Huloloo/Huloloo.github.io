# Privacy Policy

**Last updated:** 2026-12-04

## Permissions

| Permission | Required | Purpose | Data handling | If denied |
| --- | --- | --- | --- | --- |
| Internet | Yes | Sync health records, consultation and tongue analysis, security | Data sent to our servers and, with your consent, to third-party AI APIs we describe below | Core online features do not work |
| Camera | No | Take a tongue photo when you choose that option | Photo used only after you confirm; not recorded with audio | You can still pick an existing photo |
| Photos / gallery | No | Select a tongue photo or optional avatar | Huloloo reads only the image you choose. The selected avatar is uploaded after you confirm and is cached on your device. The tongue photo is sent for analysis when you confirm | Avatar selection or gallery-based tongue analysis unavailable |
| Third-party account sign-in (Apple or Google) | **No** on current Huloloo App builds | — | We do **not** ask you to authorize Apple, Google, or similar platform logins to use the App | — |
| Local authentication (e.g. Face ID / Touch ID) | No | Optional lock when opening Huloloo App (shipped and available in settings) | Biometrics are verified only on your device by the OS; we do not receive or store biometric templates | Optional app lock unavailable |
| Contacts, microphone, location | No | — | Not requested | — |

## Data

| Data type | Collected | Purpose | Retention |
| --- | --- | --- | --- |
| App-scoped device identifier | Yes | Link your records to this install on our servers (a random UUID generated on your device) | Until account deletion |
| Platform sign-in identifiers, email, or contact from Apple or Google | **No** | — | **Not collected** |
| Optional first and last name | If you provide a name | Display your chosen name on this device install | Until replaced, removed, or the account is deleted |
| Optional avatar | If you select and confirm a photo | Store it with your device-scoped record and cache it on your device | Until replaced, removed, or the account is deleted |
| Consultation messages and health records you enter | Yes | Consultation, records, analysis and history | Kept long term until you delete the relevant records or your account |
| Optional date of birth | If you enter it in Profile or Five Elements | Saved to your Five Elements profile and cached on your device for future calculations | Until you delete your Five Elements data or your account |
| Tongue photos and derived features | If you submit | Tongue analysis and history | Same as other records |
| AI-generated replies and reports | Yes | Show results and history | Same as other records |
| Optional 1:1 expert reading (paid) | If you book and message | Human staff reply using your message and relevant chart / daily context | Same as other records for the booking thread |
| Apple in-app purchase metadata | If you buy expert reading | Verify the purchase with Apple, link it to your booking, prevent fraud | Transaction and product identifiers and verification payloads—not used to log you in |
| Operational / security logs | Yes | Security, abuse prevention, troubleshooting | As needed for those purposes or to meet legal obligations |
| Support email you send us | If you contact us | Respond to requests | As needed for the request |
| Advertising ID / ad tracking | No | — | — |
| HealthKit / platform health databases | No | — | — |

## 1. General provisions

- **Yaobuer (Shanghai) Biotechnology Co., Ltd.** (“we”, “us” or “our”) operates **Huloloo App**, a mobile wellness and health-record tool. Our registered address is No. 700 Yishan Road, Xuhui District, Shanghai, China. This Privacy Policy explains what we collect, how we use it, how we share it, how long we keep it, and your choices.
- Huloloo App lets you use wellness consultations, tongue-image analysis, health records and related support **without** authorizing third-party platform sign-in. A random device identifier on your phone links your records to our servers for that install.
- **Distribution:** Huloloo App is **not offered on the China mainland App Store**. This English policy at **https://en.huloloo.com/privacy/** applies where you lawfully obtain Huloloo App.
- **Sensitive information:** Consultation text, tongue photos and inferred health characteristics may be sensitive personal data. Removing a name does not make them anonymous. Do not submit IDs, others’ health data, full-face photos unrelated to the service, or unrelated personal content.
- By using Huloloo App, you acknowledge this Policy. If you do not agree, stop using Huloloo App.
- We may update this Policy. Material changes will be notified in Huloloo App or on our website; the “Last updated” date will change. Uses that need new consent will not rely on continued use alone.

## 2. What we collect and what we do not collect

**We collect** the categories in the table above when you use the related feature.

**We do not use Sign in with Apple, Google sign-in, or similar platform logins** on current Huloloo App builds, and we **do not collect** platform profile data, email, or contacts from those providers. We do not collect data for advertising tracking, selling data to brokers, or building marketing profiles from your health content.

We use the system photo picker for the tongue photo or profile image you choose. iOS controls photo permissions and lets you change the access you grant. Huloloo uses only the image you select. When you confirm a profile photo, the App uploads it to our servers, where we store it with your account, and caches it on your device. We resize the uploaded avatar and remove its image metadata. It uploads a tongue photo only when you confirm the analysis. We do not scan your library or request contacts, microphone, calendars, SMS, or precise location. Network use still involves IP addresses.

**App identity:** Huloloo App creates a server-side record tied to a **random UUID stored on your device** (not your Apple ID, Google account, phone number, or advertising identifier). You can edit your display name, optional avatar, and other profile fields you choose to enter. We do not pull your name or photo from Apple, Google, or the platform contact list.

**On your device:** Language, theme, optional Face ID / Touch ID lock preferences, and local drafts may stay on the device. Clearing local data is not the same as deleting server data.

## 3. Platform permissions we request

We ask for permissions in context when a feature needs them. You can change or revoke them in device settings. Revoking camera or photo access does not delete content already uploaded (see Section 10).

**Biometric app lock (Face ID / Touch ID):** When you turn this on in Huloloo App settings, the operating system verifies you before showing content. We do not receive biometric data or templates—only a success/failure signal from the OS APIs you control.

## 4. AI processing and third-party services

Consultation text is processed on systems we manage, including retrieval-augmented generation. With your permission, we send consultation text, relevant chat history and structured health findings to DeepSeek to produce replies and reports. DeepSeek also helps write daily summaries and Five Elements explanations when you use those features. Our servers prepare the selected tongue photo and run preliminary image checks. Only the final analysis sends the prepared photo to Alibaba Cloud Qwen.

| Recipient | Entity | Model | Data sent | Region / retention |
| --- | --- | --- | --- | --- |
| DeepSeek | Hangzhou DeepSeek Artificial Intelligence Basic Technology Research Co., Ltd. | deepseek-v4-flash | Consultation text, relevant chat history and health findings. Daily check-in answers, recent health feedback and calculated results. Birth date and calculated Five Elements results. | China — see [DeepSeek Open Platform Terms of Service](https://cdn.deepseek.com/policies/en-US/deepseek-open-platform-terms-of-service.html) |
| Alibaba Cloud Qwen | Alibaba Cloud Computing Ltd. | qwen3-vl-plus | Prepared tongue photo and analysis instructions for the final analysis | China — provider retention depends on the applicable API terms and configuration. See [Alibaba Cloud Model Studio data handling FAQ](https://help.aliyun.com/zh/model-studio/faq-about-alibaba-cloud-model-studio) |

API calls to third-party models do not attach your device identifier or avatar. Text and images may still identify you.

**Separate consent:** Before a feature first sends data to third-party AI, we describe the recipient, data and purpose and ask you to confirm. You can decline the request or withdraw permission for consultation and reports, tongue analysis, daily check-ins, and Five Elements in Settings under Permissions. Choices are stored on this device. Withdrawal stops future transfers for that feature on this device. You can still view and delete saved records.

## 5. How we use data

- Provide features you request, including records, consultations, tongue analysis and profile photos. When we generate a new health summary, we combine current information with available prior tongue analyses, daily records and follow-up answers.
- Operate, secure and improve Huloloo App, prevent abuse, and meet legal obligations.
- We **do not sell** personal information. We **do not** use health content for ads or public display.
- We **do not** use your consultations, tongue photos, records or results to train or fine-tune our own models for other users. Where our contracts and provider settings allow, we configure third-party AI services **not to use your content for model training**; **caching, abuse prevention, billing and provider-specific retention may still apply** (see Section 4 and each provider’s policy).

**Legal bases (where required):** Basic service under our agreement with you; sensitive health processing and third-party AI under your **explicit consent**; legal obligations under applicable law.

**Infrastructure:** We use **Tencent** cloud services for storage and networking in **China** (primary and backup). See [Tencent Cloud privacy documentation](https://cloud.tencent.cn/document/product/301/11470). Apple provides iOS distribution, optional Face ID / Touch ID APIs on your device, and **in-app purchase processing** when you buy expert reading. We do not receive biometric data or your Apple ID password. Payment is handled by Apple under [Apple’s privacy policy](https://www.apple.com/legal/privacy/); we receive only what StoreKit and our servers need to validate the transaction and deliver the digital service. App stores for future platforms may apply their own policies.

## 6. Health content and your responsibilities

- Huloloo App provides **general wellness information**, not diagnosis or treatment. AI output can be wrong or incomplete.
- Do not submit emergency medical information expecting clinical response. Seek qualified care and local emergency services when needed.
- You are responsible for what you enter and share, including through the device share feature.

## 7. Minors

Huloloo App is for people **18 years or older**. We do not knowingly build health profiles for children. If we learn we collected a minor’s data by mistake, we will stop processing and delete it.

## 8. Storage, retention and transfers

Names, avatars, health records and tongue photos are stored on servers we manage in **China** (primary and backup). The App retrieves your profile and cloud records from our servers. You can remove your profile photo in Data Management. Your device settings control iOS device backups.

We keep your records, including consultation messages, long term so you can review them and use your history. After you confirm a deletion in the App, we delete the selected data from active systems during that request. Account deletion also removes the account and its associated active records. Backup copies expire under their separate retention schedules. AI providers handle copies they receive under the applicable API terms.

**Operational and security logs** may include authentication events, abuse and rate-limit signals, IP addresses, request times and statuses, and model usage metrics. We keep these logs for troubleshooting, security, and applicable legal requirements.

**Cross-border processing:** Your personal data (including chat messages and tongue images) is stored on servers located in the People's Republic of China. If you use Huloloo App from outside China, this may involve a cross-border transfer to that location; we provide additional notices and obtain separate consent where applicable law requires. Distribution through an overseas App Store does not mean data is processed only in the United States.

## 9. Security

We use measures appropriate to the risk, including HTTPS, access controls and least privilege. Credentials use secure storage on the device. Optional Face ID / Touch ID adds a device-level lock before Huloloo App content is shown. No system is perfectly secure; we will notify users and authorities when the law requires.

## 10. Your rights and choices

- In **Data Management**, you can delete conversations, tongue photos and analyses, health summaries or your saved profile photo. You can also delete your account there. To withdraw a saved AI permission, open **Permissions** in Settings. Daily check-in requests permission for each submission.
- **Account deletion:** In Settings you can delete the **device-scoped account** and associated server data for this install. Current builds do **not** use Sign in with Apple or Google sign-in for Huloloo identity—no separate platform de-authorization step. Clearing the App or signing out of a **sandbox Apple ID** used only for App Store payments does **not** delete your Huloloo records; use Data Management or account deletion in the App. Uninstalling without deletion may leave cloud records until you delete them or the account.
- For access, correction, deletion, portability, restriction, objection or questions, email us below. We respond within the applicable legal deadlines.

## 11. Changes

This Policy is published at **https://en.huloloo.com/privacy/**. Huloloo App opens this URL in your default browser from Settings.

## Contact

For privacy requests and questions: [huloloo@huloloo.com](mailto:huloloo@huloloo.com)
