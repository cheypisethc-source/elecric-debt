របៀបដំឡើងជា Mobile App (Add to Home Screen)
=============================================

កញ្ចប់នេះមាន៖
- index.html (កម្មវិធីឆែកអ្នកជំពាក់ថ្លៃភ្លើង)
- manifest.json (ព័ត៌មាន PWA, ឈ្មោះ, ពណ៌, icons)
- sw.js (Service Worker សម្រាប់ប្រើ Offline)
- icons/icon-192.png, icon-512.png, apple-touch-icon.png

វិធីដាក់លើទូរស័ព្ទងាយបំផុត (ឥតគិតថ្លៃ)៖
1. ពន្លា (unzip) ឯកសារនេះ។
2. Upload ថត (folder) ទាំងមូលទៅ Netlify Drop (https://app.netlify.com/drop) ឬ GitHub Pages / Cloudflare Pages ដើម្បីទទួលបានតំណ HTTPS ផ្ទាល់ខ្លួន។
3. បើកតំណ HTTPS នោះលើទូរស័ព្ទ៖
   - Android (Chrome): ចុច ⋮ -> Install app ឬ Add to Home screen
   - iPhone (Safari): ចុច Share -> Add to Home Screen
