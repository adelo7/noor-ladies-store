================================================================
  NOOR LADIES STORE — ANDROID APP (PWA) INSTALL GUIDE
================================================================

Yeh folder ready-to-deploy PWA build hai (HTML + CSS + JS + Icons + Service Worker).
Isko Android mobile par bilkul REAL APP ki tarah chalane ke 2 asaan tariqay hain:

----------------------------------------------------------------
TARIQA 1 (BEST & PERMANENT — FREE HOSTING IN 30 SECONDS):
----------------------------------------------------------------
1. Apne PC ya mobile browser mein yeh website kholein:
   https://app.netlify.com/drop
   (Free account banayein ya drag & drop karein)
2. "noor-ladies-store-deploy-pwa.zip" ko direct Netlify Drop par drag karein.
   (Ya zip ko extract kar ke andar wali files drop karein — index.html root par hai!)
3. Netlify aap ko ek FREE HTTPS link de dega, jaise:
   https://noor-ladies-store-xyz.netlify.app
4. Ab woh link apne ANDROID MOBILE ke CHROME browser mein kholein.
5. Chrome ke top-right 3 dots (:) menu par tap karein ->
   "Install app" ya "Add to Home screen" par tap karein.
6. Done! Pink "N" icon aap ke mobile home screen par app ki tarah aa jayega
   aur OFFLINE bhi kaam karega!

Other free options (same ZIP files work!):
- Cloudflare Pages (Direct Upload)
- Vercel
- GitHub Pages

----------------------------------------------------------------
TARIQA 2 (LOCAL WI-FI — PC SE MOBILE PAR TESTING):
----------------------------------------------------------------
1. PC par "START_STORE.bat" chalayein.
2. Console mein "Network: http://10.x.x.x:5173/" wala link apne
   Android phone (same Wi-Fi par) Chrome mein kholein.
3. Note: Full PWA "Install app" aur offline caching ke liye HTTPS link
   (Tariqa 1) zaroori hota hai.

----------------------------------------------------------------
DATA BACKUP REMINDER:
----------------------------------------------------------------
Har entry browser ke local storage mein auto-save hoti hai.
Haftay mein aik dafa:
  Store Settings -> Backup & Export Center -> Full Backup (JSON)
download kar ke Google Drive ya mobile mein safe rakhein!
================================================================
