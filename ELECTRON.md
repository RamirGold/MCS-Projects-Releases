# Electron Application Guide

This is a **true standalone Electron desktop application** - no server, no web server, just a regular desktop program you can install and uninstall like any other application.

## How It Works

### Production Build (The Real App)
- **Static Export**: The Next.js app is built as static HTML/CSS/JS files
- **File Protocol**: Electron loads the app directly from the file system using `file://` protocol
- **No Server**: Zero server processes - completely standalone
- **SQLite Database**: All data is stored in a local SQLite database file

### Development Mode (Optional, for Coding Only)
- **Dev Server**: Temporarily uses Next.js dev server for hot reloading
- **Not Part of Final App**: This server is ONLY used when developing
- **Falls Back**: If no dev server is found, loads from static files instead

## Development

### Running in Development Mode

**Option 1: With Hot Reloading (For Active Development)**

```bash
npm start
```

This will:
1. Start the Next.js development server (temporary, ONLY for development)
2. Automatically launch Electron and connect to the dev server
3. Changes to your code will automatically refresh the app
4. **Note**: The dev server is NOT part of the final app - it's just a development tool

**Option 2: Test True Standalone Build (Recommended for Testing)**

```bash
npm run electron:dev
```

This will:
1. Build the Next.js app as static files (outputs to `out/` directory)
2. Fix all asset paths to work with `file://` protocol
3. Launch Electron to load the static files (NO SERVER - true standalone)
4. **This is identical to the production build** - what users will actually install

### Development Features

- **Hot Reloading**: Code changes automatically refresh when using `npm start`
- **Fullscreen**: App starts maximized on launch
- **DevTools**: Automatically opened in Electron during development
- **LocalStorage**: Works perfectly for data persistence
- **All Features**: Pages, routing, and components work normally

## Building for Production

### Create Production Build

```bash
npm run electron:build
```

This will:
1. Build the Next.js application as static files
2. Package everything into a standalone Electron application
3. Create installers for your platform:
   - **macOS**: `.dmg` file
   - **Windows**: `.exe` installer (NSIS)
   - **Linux**: `.AppImage` file

### Create Unpacked Build (for testing)

```bash
npm run electron:pack
```

This creates an unpacked directory you can test without creating an installer.

### Output

The built applications will be in the `dist/` directory. You can:
- **Install** the application like any other program
- **Uninstall** it through your system's standard uninstall process
- **Run** it without any dependencies or server requirements

## Application Structure

- `electron/main.js` - Main Electron process (loads static files, no server)
- `electron/preload.js` - Preload script for secure context bridge
- `src/types/electron.d.ts` - TypeScript definitions for Electron APIs
- `out/` - Static export output (created by `npm run build`)

## Production Build Features

✅ **True Standalone**: No server, no dependencies, just install and run
✅ **Offline First**: Works completely offline (except external API calls)
✅ **SQLite Database**: All data persisted to local database
✅ **File Protocol**: Loads directly from disk using `file://` protocol
✅ **No Web Server**: Zero server processes in production
✅ **Standard Desktop App**: Installs/uninstalls like any other program
✅ All Next.js pages and routing (client-side)
✅ All React components and functionality

## Limitations

- **No API Routes**: Next.js API routes don't work in static export (not needed - app uses localStorage)
- **No Server-Side Rendering**: All rendering is client-side (faster startup)
- **No Hot Reloading**: Need to rebuild after changes (standard for desktop apps)

## Troubleshooting

### App File Not Found Error

If you see "Application files not found":
1. Make sure you've built the app: `npm run build`
2. Check that the `out/` directory exists and contains `index.html`
3. Rebuild: `npm run build && npm run electron:dev`

### CSS/Styling Not Loading

If the app looks unstyled (plain HTML):
1. Delete the `out/` and `.next/` directories
2. Rebuild completely: `npm run build`
3. The build script automatically fixes asset paths for the `file://` protocol
4. Launch: `npm run electron`

### Port Already in Use

This shouldn't happen since we're not using a server, but if you see port-related errors, make sure no other Next.js dev server is running.

### Build Issues

If you encounter build issues:
1. Make sure all dependencies are installed: `npm install`
2. Clear Next.js cache: `rm -rf .next out`
3. Rebuild: `npm run build && npm run electron:build`

## Platform-Specific Notes

### macOS
- Code signing may be required for distribution
- Gatekeeper may need to be bypassed for unsigned apps during development

### Windows
- Windows Defender may flag unsigned executables
- Consider code signing for production distribution

### Linux
- AppImage requires `fuse` to be installed
- Alternatively, you can build `.deb` or `.rpm` packages by modifying `electron-builder` config

## Customization

### Window Size
Edit `electron/main.js`:
```javascript
mainWindow = new BrowserWindow({
  width: 1400,  // Change default width
  height: 900,  // Change default height
  // ...
});
```

### App Icon
Place your icon at `public/favicon.ico` or update the path in `electron/main.js`:
```javascript
icon: path.join(__dirname, '../public/your-icon.ico'),
```

### App Metadata
Edit the `build` section in `package.json`:
```json
"build": {
  "appId": "com.yourcompany.yourapp",
  "productName": "Your App Name",
  // ...
}
```
