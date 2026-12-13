# kwtSMS

Send SMS from Claude Code through [kwtSMS](https://www.kwtsms.com), the Kuwaiti SMS gateway. Tell Claude what to send
and to which number, in English or Arabic: it writes the message, checks the number, shows you the cost, and sends when
you approve. It also helps developers build SMS and OTP into their apps.

kwtSMS delivers to Zain, Ooredoo, STC and Virgin in Kuwait and to more than 200 countries, with your own Sender ID.

## What it adds

- **SMS tools** from the hosted kwtSMS server (`https://mcp.kwtsms.com/mcp`), one phone number per call:
  - `preview_sms`: checks the number, cleans the message, counts SMS parts and credits. Sends nothing.
  - `send_test_sms`: test send, not delivered to any phone.
  - `send_sms`: real SMS, only when you allowed live sending at sign-in. Claude asks you before each one.
  - `get_balance`, `list_sender_ids`, `check_coverage`, `validate_numbers`, `get_message_status`.
- **A kwtSMS skill**: one SMS to one person, customer notices, alerts to yourself, SMS login codes (OTP), Arabic and
  English messages that fit in one SMS, and what each kwtSMS error code means.

## Example prompts

- "What is my kwtSMS balance, and which Sender IDs do I have?"
- "Write a short Arabic message telling 965XXXXXXXX that their order is ready, and show me the preview and the cost."
- "When the build finishes, text me the result."
- "Add SMS login codes (OTP) to this app with kwtSMS, and test it in test mode."

To send one message to many people, use the Send SMS page of your kwtSMS account.

## What it sends and where

The SMS tools run on the kwtSMS server at `https://mcp.kwtsms.com/mcp`, which calls only the kwtSMS API with your
account. You type your API password on a kwtSMS sign-in page in your browser; Claude never sees it.
Privacy policy: https://www.kwtsms.com/privacy.html

## Safe by default

- Every send starts as a preview: number, SMS parts and credits.
- Test messages are not delivered. Their credits are held until you delete them from the Queue in your kwtSMS
  account.
- Real sending works only if you allowed live sending when you signed in, and Claude asks you before each real send.
- Your Sender ID is chosen at sign-in: Claude cannot pick another one.

## Set up in 3 steps

1. Open a free kwtSMS account: https://www.kwtsms.com/cportal/signup/?utm_source=ai&utm_medium=readme&utm_campaign=integrations
2. Install the plugin: `claude plugin install kwtsms --marketplace kwtsms/kwtsms-ai`
3. Sign in once: type `/mcp` in Claude Code, pick `kwtsms` and choose Authenticate. A kwtSMS page opens in your browser:
   enter your API username and API password (from the API Information page of your account; not your mobile number
   or account login), pick your Sender ID, and choose whether live sending is allowed (off by default).

Then ask: "What is my kwtSMS balance?"

## Troubleshooting

- **ERR003, wrong username or password**: use the API username and password from the API Information page. Stop and
  check them before trying again: repeated wrong-password calls from one address get that address blocked. If that
  happened, fix the password and contact kwtSMS support to unblock it.
- **Test message did not arrive**: test sends are never delivered. Sign in again from `/mcp` and allow live sending
  for real SMS.
- **"Live sending is switched off"**: sign in again from `/mcp` and allow live sending.
- **The tools do not appear**: type `/mcp`, pick `kwtsms` and choose Authenticate.

## بالعربي

أرسل رسائل SMS من Claude Code عبر kwtSMS إلى رقم واحد في كل مرة. اكتب ما تريد إرساله ولمن، فيكتب الرسالة ويتحقق من
الرقم ويعرض عدد النقاط قبل الإرسال، ولا يرسل إلا بموافقتك. الإرسال التجريبي لا يصل إلى الهاتف، والإرسال الفعلي
متوقف حتى تسمح به عند تسجيل الدخول. افتح حساباً مجانياً على https://www.kwtsms.com/cportal/signup/?utm_source=ai&utm_medium=readme&utm_campaign=integrations
ثم سجّل الدخول من `/mcp` باسم المستخدم وكلمة المرور من صفحة تفاصيل البوابة في حسابك.

## Support

Help: https://www.kwtsms.com/support.html | FAQ: https://www.kwtsms.com/faq/ |
API reference: https://www.kwtsms.com/api-documentation.html | Issues: https://github.com/kwtsms/kwtsms-ai/issues

## License

MIT, (c) kwtSMS (BoxLink Center).
