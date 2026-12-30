# Abhishek With Success — वेबसाइट सेटअप

यह Vite + React starter website है। अभी यह **डिजाइन और फ्रंटएंड starter** है; असली payment, login और paid video access चालू करने के लिए backend जोड़ना जरूरी है।

## 1. अपने कंप्यूटर पर चलाएँ
1. Node.js का LTS version install करें।
2. इस folder में terminal खोलें।
3. `npm install`
4. `npm run dev`
5. Terminal में दिया local URL खोलें।

## 2. Vercel पर फ्री deploy
1. GitHub पर नया repository बनाएँ और इस project की सभी files upload करें।
2. https://vercel.com पर GitHub से sign in करें।
3. Add New → Project → अपना repository Import करें।
4. Framework preset Vite चुनें। Build command `npm run build`, Output directory `dist` रखें।
5. Deploy दबाएँ। आपको `*.vercel.app` URL मिलेगा।

## 3. Razorpay — जरूरी सुरक्षा
- Razorpay account बनाकर KYC/merchant onboarding पूरा करें।
- Razorpay Key Secret कभी भी frontend या GitHub में न रखें।
- Payment order हमेशा server/backend पर create करें।
- Razorpay signature server पर verify होने के बाद ही student को course access दें।
- इस starter में `src/main.jsx` में placeholder है; यह अभी payment collect नहीं करता।
- Live payment के लिए Vercel serverless API/backend integration जोड़ना होगा। API secret को Vercel Project → Settings → Environment Variables में रखें।

## 4. YouTube videos
- `src/main.jsx` में `COURSE_VIDEO_ID` placeholder है। वास्तविक video player जोड़ने के लिए इसे अपने वीडियो ID से बदलें और course player route/backend में रखें।
- Unlisted YouTube वीडियो का link रखने वाला कोई भी व्यक्ति उसे देख सकता है। Unlisted का अर्थ DRM या download protection नहीं है।
- वेबसाइट के अंदर embed करने पर भी screen recording को पूरी तरह रोकना संभव नहीं है।
- संवेदनशील paid course के लिए उचित access control वाला video hosting provider चुनें।

## 5. अभी क्या बाकी है?
- वास्तविक course lessons और preview video जोड़ना।
- Razorpay order creation + webhook/signature verification।
- Student authentication, purchase database और access control।
- Admin dashboard।
- Terms, Privacy Policy, Refund/Cancellation Policy और Contact details।
- Payment/account setup किसी वयस्क account owner/अभिभावक की मदद से पूरा करें, यदि आप 18 वर्ष से कम हैं।

**महत्वपूर्ण:** केवल इस frontend को deploy करने से भुगतान या student login चालू नहीं होगा। पहले backend integration और testing करें।
