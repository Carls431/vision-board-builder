# Vision Board Builder

A full-featured web application for creating printable vision boards. Users can browse categorized images, quotes, and affirmations, select their favorites, and generate an A4 PDF with cut guides.

## Features

- 📁 **Category-Based Organization**: Browse items by theme (Gym, Travel, Career, Family, Health, Manifestation, Quotes, Affirmations, Icons)
- 📤 **Image Upload**: Drag-and-drop upload directly in the browser with automatic categorization
- 🔐 **Admin Authentication**: Password-protected upload system (default: admin123)
- 🚫 **Duplicate Detection**: Automatic detection of duplicate files using hash comparison
- 🤖 **AI Tagging**: Smart category suggestions based on keywords in title/content
- 🖼️ **Visual Gallery**: Easy-to-use grid interface for browsing and selecting items with actual image display
- 📋 **Selection Management**: Track selected items in a dedicated panel
- 📄 **PDF Generation**: Generate A4 printable PDFs with cut guides
- ✂️ **Print-Ready**: Optimized layouts with cut lines for easy assembly
- 🔄 **Reusable Template**: Easy to add new images and regenerate PDFs
- 🎨 **Pre-loaded Content**: Sample images included for all categories

## Getting Started

### Installation

```bash
npm install
```

### Development

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

### Production Build

```bash
npm run build
npm start
```

## Adding New Content

### Method 1: Web Interface Upload (Recommended) 🆕

1. Click the "📤 Upload" button in the header
2. Drag and drop an image or click to browse files
3. Select the category from the dropdown
4. Choose the type (Image, Quote, Affirmation, or Icon)
5. Optionally add a title and/or content text
6. Click "Upload" - the image is automatically saved and added to the gallery

### Method 2: Manual File Addition

1. Place your images in the appropriate category folder in `public/categories/`:
   - `public/categories/gym/` - Gym & fitness images
   - `public/categories/travel/` - Travel destinations
   - `public/categories/career/` - Career & success
   - `public/categories/family/` - Family & friends
   - `public/categories/health/` - Healthy lifestyle
   - `public/categories/manifestation/` - Manifestation content
   - `public/categories/quotes/` - Inspirational quotes
   - `public/categories/affirmations/` - Positive affirmations
   - `public/categories/icons/` - Icons and graphics

2. Update `data/items.ts` to add the new item:

```typescript
{
  id: 'unique-id',
  type: 'image', // or 'quote', 'affirmation', 'icon'
  category: 'gym', // match the folder name
  title: 'Your Title',
  src: '/categories/gym/your-image.jpg',
  selected: false,
}
```

### Adding New Categories

1. Create a new folder in `public/categories/your-new-category/`
2. Add the category to `data/categories.ts`:

```typescript
{
  id: 'your-new-category',
  name: 'Your Category Name',
  icon: '🎯',
  description: 'Category description',
}
```

3. Add items to `data/items.ts` with the matching category ID

## Project Structure

```
vision-board-builder/
├── app/
│   ├── layout.tsx          # Root layout with metadata
│   └── page.tsx            # Main application page
├── components/
│   ├── CategorySidebar.tsx # Category navigation
│   ├── ImageGallery.tsx    # Item browsing interface
│   └── SelectedPanel.tsx   # Selected items management
├── data/
│   ├── categories.ts       # Category definitions
│   └── items.ts           # Vision board items data
├── public/
│   └── categories/        # Image assets organized by category
├── types/
│   └── index.ts           # TypeScript type definitions
└── utils/
    └── pdfGenerator.ts    # PDF generation logic
```

## Customization

### PDF Layout

Modify `utils/pdfGenerator.ts` to customize:
- Page size (currently A4)
- Grid layout (columns, spacing)
- Styling (colors, fonts)
- Cut guide styles

### UI Styling

The app uses Tailwind CSS. Modify component files to adjust:
- Colors
- Spacing
- Layout
- Typography

## Tech Stack

- **Next.js 16** - React framework
- **TypeScript** - Type safety
- **Tailwind CSS** - Styling
- **jsPDF** - PDF generation

## License

This project is open source and available for personal and commercial use.

## Support

For questions or issues, please refer to the project documentation or contact the development team.
