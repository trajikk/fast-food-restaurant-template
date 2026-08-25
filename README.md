# Fast Food Restaurant Website Template

A modern, fully responsive fast food restaurant website template built with Tailwind CSS and Lucide Icons. Features dark theme, interactive menu filtering, location details, customer reviews, and mobile-optimized design.

## 🚀 Features

- **Responsive Design** - Mobile-first approach, looks great on all devices
- **Dark Theme** - Professional dark UI with orange accent colors
- **Interactive Menu** - Category filtering (Wings, Boneless, Sides, etc.)
- **Location & Hours** - Embedded Google Maps, operating hours, contact info
- **Customer Reviews** - Social proof section with testimonials
- **Sticky Mobile CTA** - Call and order buttons always accessible on mobile
- **Fast Load Times** - CDN-based Tailwind CSS and no dependencies
- **Accessible** - Semantic HTML, ARIA labels, keyboard navigation

## 🎨 Customization Guide

### 1. **Colors & Branding**
Update the color scheme in the `<script>` section (Tailwind config):

```javascript
colors: {
  brand: {
    orange: '#FF5400',  // Primary color
    red: '#D62222',     // Secondary/highlight
    dark: '#0F1115',    // Dark background
    card: '#181A20',    // Card background
    gold: '#FFB800',    // Accent color
  }
}
```

Replace these hex codes with your restaurant's brand colors.

### 2. **Business Information**

#### Restaurant Name & Location (Navbar + Footer)
Find and replace:
- `WINGS N EXTRAS` → Your restaurant name
- `Baton Rouge, LA` → Your city
- `1295 N Sherwood Forest Dr, Ste A` → Your address

#### Phone Number
Replace `2252184448` (appears multiple times):
- Announcement bar
- Navbar
- Mobile menu
- Contact section
- Footer

#### Operating Hours
Update the hours section in the `Location, Hours & Contact` section:
```html
<li class="flex justify-between gap-6"><span>Mon – Thu:</span> <span class="text-zinc-200">11:00 AM – 9:00 PM</span></li>
```

### 3. **Menu Items**

Each menu item is in a `.menu-card` div with a `data-category` attribute:
```html
<div class="menu-card" data-category="wings">
  <!-- Update these fields: -->
  <img src="IMAGE_URL" alt="Item name" />
  <h3>Item Name</h3>
  <p>Item description</p>
  <span class="text-brand-gold">$PRICE</span>
  <span class="absolute top-3 left-3">BADGE</span>
</div>
```

**Categories:**
- `data-category="wings"` - Traditional Wings
- `data-category="boneless"` - Boneless & Tenders
- `data-category="extras"` - Sides & Extras

### 4. **Sauce/Flavor Section**

Update the 4 flavor cards with your sauces:
- Change heat level (flame icons count: 1, 2, 3, or 4)
- Update flavor names and descriptions
- Adjust badge labels and colors

### 5. **Hero Section**

Replace the hero image:
```html
<img 
  src="https://images.unsplash.com/photo-1567620832903-9fc6debc209f?q=80&w=1000&auto=format&fit=crop" 
  alt="Your wings"
/>
```

Update the tagline:
```html
<h1>CRISPY WINGS.<br/>
<span class="text-transparent bg-clip-text bg-gradient-to-r from-brand-orange to-brand-gold">BOLD SAUCES.</span><br/>
LOADED SIDES.</h1>
```

### 6. **About Section**

- Replace the about image URL
- Update the "About Us" heading and paragraphs
- Modify the badge text (currently "100% Fresh & Cooked To Order")
- Update feature boxes

### 7. **Customer Reviews**

Find the reviews section and update:
```html
<p class="text-zinc-300 text-sm italic leading-relaxed">
  "Your customer testimonial here"
</p>
<span class="font-heading font-bold text-white text-sm">Customer Name</span>
<span class="text-xs text-zinc-400">Review Source</span>
```

### 8. **Maps Integration**

Replace the Google Maps embed URL with your location:
```html
<iframe 
  src="https://maps.google.com/maps?q=YOUR+ADDRESS&t=&z=15&ie=UTF8&iwloc=&output=embed"
  ...
></iframe>
```

Replace `YOUR+ADDRESS` with your full address (use `+` instead of spaces).

### 9. **Announcement Bar**

Update the top banner message:
```html
<span>Your announcement text here! Order Direct & Save.</span>
```

## 📱 How It Works

### Mobile Menu Toggle
- Hamburger menu appears on devices < 768px width
- Click to open/close navigation
- Auto-closes when a link is clicked

### Menu Filtering
- Click category buttons to filter menu items
- Uses `data-category` attribute to show/hide items
- JavaScript handles toggle logic (see bottom of HTML)

### Dynamic Year
- Footer automatically shows current year via JavaScript

## 🔧 Technical Details

- **Tailwind CSS** - Utility-first CSS framework (via CDN)
- **Lucide Icons** - Beautiful icons (via CDN)
- **Google Fonts** - Outfit (headings) & Plus Jakarta Sans (body)
- **No Build Process** - Works with just HTML, no npm required
- **SEO Friendly** - Meta tags, semantic HTML, descriptive alt text

## 📝 Meta Tags to Update

Update these in the `<head>` section:
```html
<title>Your Restaurant Name | Your Tagline</title>
<meta name="description" content="Your restaurant description for search engines">
```

## 🚀 Deployment

### Option 1: GitHub Pages
1. Push this repo to GitHub
2. Go to Settings → Pages
3. Set source to `main` branch
4. Your site is live at `https://username.github.io/repo-name`

### Option 2: Netlify
1. Connect your GitHub repo
2. Build command: (leave blank - no build needed)
3. Publish directory: `/` (root)

### Option 3: Any Web Host
Simply upload `index.html` to your hosting provider's root directory.

## 🎯 Quick Customization Checklist

- [ ] Update restaurant name (3+ places)
- [ ] Update phone number (5+ places)
- [ ] Update address and maps embed
- [ ] Change brand colors in Tailwind config
- [ ] Replace menu items (6 cards)
- [ ] Update sauce/flavor section
- [ ] Add your images (hero, about, menu)
- [ ] Update customer reviews
- [ ] Update operating hours
- [ ] Update meta title and description
- [ ] Test on mobile devices

## 📸 Image Recommendations

- **Hero Image:** 1000x1000px, high-quality food photo
- **Menu Items:** 800x800px, clear product photos
- **About Section:** 1000x1000px, kitchen/restaurant photo
- All images used via Unsplash links (free to use)

## 🎨 Color Usage

- **Brand Orange (#FF5400)** - Primary buttons, highlights, accents
- **Brand Red (#D62222)** - Badges, announcement bar
- **Brand Gold (#FFB800)** - Secondary accents, price tags
- **Dark (#0F1115)** - Main background
- **Card (#181A20)** - Card backgrounds
- **White/Gray** - Text, borders

## 💡 Pro Tips

1. **Performance:** All resources are CDN-based, so no local dependencies
2. **Customization:** Use Tailwind utility classes to adjust styling
3. **Mobile First:** Always test on mobile (use browser dev tools)
4. **Accessibility:** Maintain alt text for images and ARIA labels
5. **SEO:** Update title, description, and use semantic HTML

## 📄 License

This template is open source and free to use for any purpose.

---

**Need Help?** Check the comments in the HTML file for section labels and structure.
