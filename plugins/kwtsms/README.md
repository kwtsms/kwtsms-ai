# kwtSMS

Send SMS from Claude Code through kwtSMS, the Kuwaiti SMS gateway. Tell Claude what to send
and to which number, in English or Arabic: it writes the message, checks the number, shows you the cost, and sends when
you approve. It also helps developers build SMS and OTP into their apps.

kwtSMS delivers to Zain, Ooredoo, STC and Virgin in Kuwait and to more than 200 countries, with your own Sender ID.

## What it adds

- **SMS tools** from the hosted kwtSMS server, one phone number per call:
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

The SMS tools run on the hosted kwtSMS server, which calls only the kwtSMS API with your account. You type your API
password on a kwtSMS sign-in page in your browser; Claude never sees it. The privacy policy is linked from this
plugin's listing.

## Safe by default

- Every send starts as a preview: number, SMS parts and credits.
- Test messages are not delivered. Their credits are held until you delete them from the Queue in your kwtSMS
  account.
- Real sending works only if you allowed live sending when you signed in, and Claude asks you before each real send.
- Your Sender ID is chosen at sign-in: Claude cannot pick another one.

## Sign in

You need a kwtSMS account (free to open on the kwtSMS website). Sign in once: in the MCP server list of Claude Code,
pick kwtsms and choose Authenticate. A kwtSMS page opens in your browser: enter your API
username and API password (from the API Information page of your account; not your mobile number or account login),
pick your Sender ID, and choose whether live sending is allowed (off by default).

Then ask: "What is my kwtSMS balance?"

## Troubleshooting

- **ERR003, wrong username or password**: use the API username and password from the API Information page. Stop and
  check them before trying again: repeated wrong-password calls from one address get that address blocked. If that
  happened, fix the password and contact kwtSMS support to unblock it.
- **Test message did not arrive**: test sends are never delivered. Sign in again from the MCP server list and allow
  live sending for real SMS.
- **"Live sending is switched off"**: sign in again from the MCP server list and allow live sending.
- **The tools do not appear**: in the MCP server list, pick kwtsms and choose Authenticate.

## بالعربي

أرسل رسائل SMS من Claude Code عبر kwtSMS إلى رقم واحد في كل مرة. اكتب ما تريد إرساله ولمن، فيكتب الرسالة ويتحقق من
الرقم ويعرض عدد النقاط قبل الإرسال، ولا يرسل إلا بموافقتك. الإرسال التجريبي لا يصل إلى الهاتف، والإرسال الفعلي
متوقف حتى تسمح به عند تسجيل الدخول. افتح حساباً مجانياً على موقع kwtSMS،
ثم سجّل الدخول من قائمة خوادم MCP في Claude Code باسم المستخدم وكلمة المرور من صفحة تفاصيل البوابة في حسابك.

## Support

Help, FAQ and the API reference are on the kwtSMS website; this plugin's listing links them. Report problems in the
Issues of this plugin's GitHub repository.

## License

MIT, (c) kwtSMS (BoxLink Center).
