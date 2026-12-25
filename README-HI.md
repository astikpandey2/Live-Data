# Vindhya Chat Android प्रोजेक्ट (Firebase Messaging आधार सहित)

यह Android Studio प्रोजेक्ट आपकी मौजूदा HTTPS वेबसाइट को WebView में खोलता है। इसमें दिए गए Firebase Android configuration (`app/google-services.json`) के साथ Firebase Cloud Messaging SDK और notification receiver जोड़ा गया है।

## Build
1. Android Studio में यह फ़ोल्डर खोलें।
2. Android SDK Platform 35 और Gradle dependencies डाउनलोड होने दें।
3. Build > Build Bundle(s) / APK(s) > Build APK(s) चुनें।

## शामिल
- आपकी Vindhya Chat वेबसाइट का WebView wrapper
- JavaScript और DOM storage
- वेबसाइट के WebRTC अनुरोध पर Android Camera/Microphone permission bridge
- Android manifest में Contacts, Gallery/Photos, Internet और Notifications permissions
- आपका Vindhya Chat launcher icon
- Firebase Android app configuration और Firebase Messaging SDK
- FCM data message आने पर message/call प्रकार की local notification

## अभी भी जरूरी / अधूरा
- इस source package को यहाँ Android SDK/Gradle से compile या real device पर test नहीं किया गया है; यह तैयार APK नहीं है।
- FCM notification तभी आएगी जब कोई trusted backend/Cloud Function सही device token पर FCM HTTP v1 message भेजे। `onNewToken` में token को authenticated backend पर सुरक्षित रूप से register करना अभी जोड़ना बाकी है।
- आपकी वेबसाइट के Firebase Realtime Database call signaling को FCM push sender से जोड़ना बाकी है। केवल client-side HTML से सुरक्षित FCM भेजना संभव नहीं; service-account credentials को कभी वेबसाइट या APK में न रखें।
- Incoming call notification tap करने पर ऐप खुलता है; Android Telecom/ConnectionService, full-screen incoming-call UI, lock-screen call experience, accept/reject actions और foreground call service अभी लागू नहीं हैं।
- Contacts और Gallery permissions की declarations अपने-आप WebView को native contacts/gallery picker नहीं देतीं। उनके लिए native bridge या Android Photo Picker/Contacts picker implementation चाहिए।
- WebRTC reliability के लिए TURN server credentials चाहिए। मूल index.html में TURN server settings खाली थीं; TURN provider से credentials लेकर signaling/ICE config में सुरक्षित तरीके से जोड़ें।
- Android 13+ पर notification permission user को allow करनी होगी।
- वेबसाइट का deployed URL वर्तमान live site है; ZIP की local index.html अपने-आप GitHub Pages पर deploy नहीं होती।

## FCM test data message
Backend से FCM HTTP v1 के जरिए data payload भेजने पर service `type=call` या `type=message`, वैकल्पिक `title` और `body` पढ़ती है। Example:
- `type`: `call`
- `title`: `आने वाली कॉल`
- `body`: `आपको कॉल आ रही है`

इस sample payload को actual caller/call ID, authentication, expiry, duplicate prevention और accept/reject signaling के साथ production backend में जोड़ना होगा।

## GitHub se APK banana (Android Studio ke bina)
1. Is ZIP ko extract karke iske andar ke sabhi files/folders apne GitHub repository ke root me upload karein. `.github/workflows/build-apk.yml` ko bhi upload hona chahiye.
2. Repository me **Actions** tab kholen.
3. **Build Vindhya Chat APK** workflow chun kar **Run workflow** dabayein (ya `main`/`master` branch par push hone par build apne aap chalega).
4. Build successful hone par run ke neeche **Artifacts** me `VindhyaChat-debug-apk` download karein. ZIP extract karne par `app-debug.apk` milega.

Yeh workflow debug APK banata hai, Play Store ke liye signed release APK/AAB nahi. Build hona calling/FCM ke production me poori tarah kaam karne ki guarantee nahi hai; FCM token ko backend me register karna, trusted server se push bhejna, TURN server set karna aur asli Android devices par testing abhi baaki hai.
