ARCHIT AI — RAX (iPhone prototype)

What this is:
- A starter web app/PWA shell for the RAX project.
- It demonstrates a chat interface, basic demo responses, optional foreground speech recognition (only if supported by the browser), and non-sensitive notes stored in this browser.

What this is NOT:
- Not a native iOS app.
- Does not listen while the iPhone is locked or in the background.
- Does not send SMS, control Instagram/WhatsApp, access contacts, or run cloud AI.
- Local notes are not an encrypted secure vault. Do not save passwords, payment details, or sensitive information.

How to try it on iPhone:
1. The files must be hosted on an HTTPS website for PWA installation/service-worker features.
2. Open the hosted HTTPS address in Safari.
3. Use Share -> Add to Home Screen.
4. Open RAX from the Home Screen.
5. Try text commands. If speech recognition is available, tap Start voice input and grant microphone permission.

To turn this into the real product:
- Build a native iOS client and a secure backend.
- Use Apple-supported Siri/App Intents/Shortcuts pathways for permitted device actions.
- Add owner authentication, encrypted storage, audit logs, rate limits, and explicit approvals for sensitive actions.
- Add model/API integrations without embedding secret API keys in the iPhone app.
- Test iOS background and lock-screen restrictions; no app can bypass Apple's platform security.

This starter has no API keys, trackers, or external network calls.
