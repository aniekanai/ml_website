# 🎨 Assets

This folder contains all static assets for the ML Learning Website project.

## 📁 Structure

```
assets/
├── README.md                 # This file
├── images/                   # Image assets
│   ├── logos/               # Brand logos and icons
│   ├── illustrations/       # Custom illustrations
│   ├── screenshots/         # App screenshots
│   └── backgrounds/         # Background images
├── icons/                   # Icon files
│   ├── favicon/            # Website favicons
│   └── app-icons/          # App icons for different platforms
├── fonts/                   # Custom fonts (if any)
├── figma/                   # Figma design exports
│   ├── components/         # Component exports
│   ├── pages/              # Page mockups
│   └── icons/              # Icon exports
├── videos/                  # Video assets (tutorials, demos)
├── documents/               # PDFs, presentations, etc.
└── data/                    # Sample datasets for ML demos
    ├── sample-datasets/     # CSV, JSON sample data
    └── model-examples/      # Pre-trained model files
```

## 🎯 Asset Guidelines

### Images
- **Format**: Use WebP for photos, SVG for icons, PNG for graphics with transparency
- **Optimization**: Compress images for web use
- **Naming**: Use kebab-case (e.g., `user-profile-illustration.webp`)
- **Sizes**: Provide multiple sizes for responsive design

### Icons
- **Format**: SVG preferred for scalability
- **Style**: Consistent with design system
- **Naming**: Descriptive names (e.g., `chevron-right.svg`)
- **Library**: Consider using icon libraries like Lucide React

### Videos
- **Format**: MP4 with WebM fallback
- **Compression**: Optimize for web delivery
- **Captions**: Include captions for accessibility
- **Thumbnails**: Generate preview thumbnails

## 🔗 Design Integration

### Figma Workflow
1. Export assets from Figma designs
2. Organize by component/page
3. Optimize for web use
4. Update component imports
5. Document usage guidelines

### Asset Management
- **Version Control**: Track changes to assets
- **CDN**: Consider using CDN for production
- **Lazy Loading**: Implement lazy loading for large assets
- **Caching**: Set appropriate cache headers

## 📊 Performance Considerations

### Optimization
- **Image Compression**: Use tools like TinyPNG or ImageOptim
- **SVG Optimization**: Remove unnecessary metadata
- **Font Loading**: Use font-display: swap for web fonts
- **Bundle Size**: Monitor asset impact on bundle size

### Loading Strategy
- **Critical Assets**: Load above-the-fold assets first
- **Progressive Loading**: Load lower priority assets later
- **Preloading**: Preload critical resources
- **Caching**: Implement proper caching strategies

---

*Asset management guidelines for the ML Learning Website project.*
