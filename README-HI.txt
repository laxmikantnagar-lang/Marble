MARBLE KHATA — Android पर चलाने का तरीका
========================================

यह एक Offline-first PWA है। इसमें कोई monthly server, account या paid subscription नहीं है। डेटा इसी फोन के browser storage (IndexedDB) में सेव रहता है।

सबसे आसान Free तरीका: GitHub Pages पर रखें
--------------------------------------------
1. GitHub पर एक नया repository बनाएँ।
2. इस ZIP की सभी files repository के root में upload करें (index.html, manifest.webmanifest, sw.js, icon.svg)।
3. Repository Settings → Pages खोलें।
4. Deploy from a branch चुनें, Branch: main और Folder: / (root) चुनें, Save करें।
5. GitHub जो https://...github.io/... लिंक दे, उसे अपने Android Chrome में खोलें।
6. Chrome के ⋮ मेन्यू में “Install app” या “Add to Home screen” दबाएँ।

पहली बार ऐप खोलने के बाद इंटरनेट के बिना भी ऐप का shell खुल सकेगा। आपकी entries और photos फोन में ही रहेंगी।

जरूरी बातें
------------
• Backup लें: सेटिंग → Backup लें। JSON file को Google Drive, फोन या किसी सुरक्षित जगह पर रखें।
• नया फोन / browser बदलने पर: पहले ऐप खोलें → सेटिंग → Restore।
• Browser data clear या ऐप uninstall करने से local data मिट सकता है। उससे पहले Backup लें।
• PDF बनाने के लिए PDF / Print खोलें और Android Print dialog में “Save as PDF” चुनें।
• WhatsApp बटन wa.me खोलता है; भेजने से पहले WhatsApp में संदेश जाँचें और Send दबाएँ।
• Credit एंट्री वर्तमान बकाया से ज्यादा होने पर ऐप रोकता है।
• Month Close के बाद उस महीने की एंट्री locked रहती हैं; Settings में Unlock उपलब्ध है।

ध्यान दें: PWA एक वेबसाइट की तरह install होती है। GitHub Pages free static hosting है; कोई backend server या database subscription नहीं चाहिए। Repository public होने पर code publicly visible होगा, लेकिन आपका party/account data repository पर upload नहीं होता।
