# 📱 Mobile Testing Checklist

## Cara Testing Responsiveness

### Method 1: Chrome DevTools
1. Jalankan dev server: `npm run dev`
2. Buka browser: `http://localhost:4321`
3. Tekan `F12` untuk buka DevTools
4. Tekan `Ctrl+Shift+M` (Windows) atau `Cmd+Shift+M` (Mac) untuk toggle device toolbar
5. Test pada devices:
   - iPhone SE (375x667)
   - iPhone 12 Pro (390x844)
   - iPad (768x1024)
   - Desktop (1920x1080)

### Method 2: Browser Resize
1. Jalankan dev server: `npm run dev`
2. Buka browser: `http://localhost:4321`
3. Resize browser window dari lebar penuh sampai 320px
4. Perhatikan:
   - ❌ Tidak ada horizontal scroll bar
   - ❌ Tidak ada text terpotong
   - ❌ Tidak ada image overflow

### Method 3: Real Device
1. Build production: `npm run build`
2. Preview: `npm run preview`
3. Akses dari mobile device di network yang sama
4. URL akan muncul di terminal

## ✅ Test Checklist

### General Layout
- [ ] Tidak ada horizontal scroll di semua breakpoint
- [ ] Container padding konsisten (px-4 lg:px-8)
- [ ] Spacing proporsional di mobile dan desktop
- [ ] Grid layout rapi (1 col mobile → 4 col desktop)

### Header
- [ ] Logo dan brand name visible
- [ ] Desktop menu hidden di mobile (md:hidden)
- [ ] Mobile drawer berfungsi dengan baik
- [ ] Header tidak overlap konten
- [ ] Backdrop blur bekerja

### Hero Section
- [ ] Heading tidak terlalu besar di mobile
- [ ] CTA buttons full width di mobile
- [ ] Stats grid tidak overflow (3 columns)
- [ ] Image proporsional
- [ ] Background gradients tidak mengganggu readability

### Promo Section
- [ ] Badge promo tidak terlalu besar
- [ ] Text tidak terpotong
- [ ] CTA button visible dan mudah diklik
- [ ] Countdown text wrap dengan baik
- [ ] Background gradient tidak terlalu gelap

### Services Section
- [ ] Cards stack vertical di mobile (1 column)
- [ ] Images load dengan aspect ratio benar
- [ ] Feature tags tidak overflow
- [ ] Price dan booking button terlihat jelas
- [ ] Hover effect bekerja (desktop only)

### Testimonials Section
- [ ] Cards grid responsive
- [ ] Rating stars terlihat
- [ ] Text quote readable
- [ ] Avatar images load dengan benar
- [ ] Social proof section tidak overflow

### Contact Section
- [ ] Contact cards stack vertical di mobile
- [ ] Google Maps embed responsive
- [ ] WhatsApp dan Instagram cards mudah diklik
- [ ] Info cards tidak overflow
- [ ] CTA banner text readable

### Footer
- [ ] Grid layout adjust di mobile (1 column)
- [ ] Links mudah diklik (min 44x44px)
- [ ] Social links berfungsi
- [ ] Copyright text tidak terpotong
- [ ] WhatsApp icon visible

### Interactive Elements
- [ ] Mobile drawer slide dengan smooth
- [ ] Drawer close button berfungsi
- [ ] Navigation links working
- [ ] Floating WhatsApp button tidak menutupi konten
- [ ] WhatsApp button size pas (48x48px mobile)
- [ ] Tooltip hidden di mobile
- [ ] Smooth scroll ke section berfungsi

### Typography
- [ ] Font minimum 12px (text-xs)
- [ ] Heading tidak terlalu besar di mobile
- [ ] Line height comfortable untuk dibaca
- [ ] No text overflow
- [ ] Font weight readable (not too thin)

### Images
- [ ] Semua images load dengan benar
- [ ] Aspect ratio maintained
- [ ] No overflow dari container
- [ ] Lazy loading bekerja
- [ ] Unsplash images load optimal

### Touch Targets (Mobile)
- [ ] Buttons minimum 44x44px
- [ ] Links mudah diklik dengan jari
- [ ] Spacing adequate antar elemen
- [ ] No accidental clicks

### Performance
- [ ] Page load < 3 seconds
- [ ] No layout shift (CLS)
- [ ] Smooth animations
- [ ] No jank/stuttering
- [ ] Images optimized

### Accessibility
- [ ] Color contrast readable
- [ ] Focus indicators visible
- [ ] Keyboard navigation works
- [ ] Screen reader friendly (semantic HTML)
- [ ] Alt text pada images

## 🐛 Common Issues to Check

### Horizontal Overflow
```bash
# Check if any element causing overflow
- Inspect elemen dengan width > viewport
- Check for negative margins
- Look for absolute positioned elements
- Verify container max-width
```

### Text Overflow
```bash
# Check for text issues
- Long words without word-break
- Fixed width containers
- Missing max-width on text blocks
```

### Image Issues
```bash
# Verify images
- Check aspect-ratio
- Verify object-fit property
- Look for missing width/height
- Check lazy loading
```

### Button Issues
```bash
# Touch targets
- Minimum 44x44px
- Adequate padding
- Clear visual feedback
- Not too close to edge
```

## 📊 Expected Results

### Breakpoint Behavior
- **< 640px:** Stack vertical, full width buttons, smaller text
- **640px-768px:** 2 columns, medium text, flexible buttons
- **768px-1024px:** 3-4 columns, standard text, inline buttons
- **> 1024px:** Full layout, large text, desktop experience

### Load Times (Target)
- First Contentful Paint: < 1s
- Largest Contentful Paint: < 2.5s
- Total Page Load: < 3s
- Time to Interactive: < 3.5s

## ✅ Sign Off

Tested by: _______________
Date: _______________
Devices tested:
- [ ] iPhone SE
- [ ] iPhone 12 Pro
- [ ] iPad
- [ ] Desktop

Status: ⬜ PASS  ⬜ FAIL

Notes:
_________________________________
_________________________________
_________________________________
