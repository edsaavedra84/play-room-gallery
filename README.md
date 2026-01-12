# Flask Image Gallery

A modern, responsive web application for uploading, viewing, and managing images with real-time updates and slideshow capabilities.

## Features

- **Image Upload**: Upload images with optional titles and descriptions
- **Responsive Gallery**: Grid-based gallery view with hover effects and smooth animations
- **Image Management**: View detailed image information and delete images
- **Real-Time Updates**: WebSocket-powered live updates across all connected clients
- **Slideshow Mode**: Auto-rotating full-screen slideshow with 30-second intervals
- **File Validation**: Supports PNG, JPG, JPEG, GIF, and WebP formats
- **Modern UI**: Beautiful gradient background with Bootstrap 5 and Font Awesome icons
- **Flash Messages**: User-friendly success and error notifications

## Screenshots

### Gallery View
- Grid layout displaying all uploaded images
- Hover effects reveal action buttons (view details, delete)
- Image metadata including upload date and file size
- Responsive design adapts to different screen sizes

### Slideshow View
- Full-screen auto-rotating display
- Automatically updates when new images are uploaded
- Perfect for displaying photos on a TV or secondary monitor

## Requirements

- Python 3.7 or higher
- pip (Python package installer)

## Installation

1. **Clone or download the repository**
   ```bash
   cd C:\projects\gallery
   ```

2. **Create a virtual environment**
   ```bash
   python -m venv venv
   ```

3. **Activate the virtual environment**
   - Windows:
     ```bash
     venv\Scripts\activate
     ```
   - Linux/Mac:
     ```bash
     source venv/bin/activate
     ```

4. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

## Running the Application

1. **Start the Flask server**
   ```bash
   python app.py
   ```

2. **Access the application**
   - Open your browser and navigate to: `http://localhost:8000`
   - Or access from other devices on your network: `http://YOUR_IP:8000`

3. **The server will:**
   - Run in debug mode (auto-reloads on code changes)
   - Listen on all network interfaces (0.0.0.0)
   - Create sample data if none exists

## Usage

### Uploading Images

1. Click the "Upload" or "Add Images" button in the navigation bar
2. Select an image file (PNG, JPG, JPEG, GIF, or WebP)
3. Optionally add a title and description
4. Click "Upload Image"
5. You'll be redirected to the gallery with a success message

**Note**: Maximum file size is 16MB

### Viewing Images

- **Gallery View** (`/`): Browse all images in a responsive grid
  - Hover over images to see action buttons
  - Click the eye icon to view detailed information
  - Click the trash icon to delete an image

- **Image Detail View** (`/image/<id>`): See full image details
  - Original filename
  - Upload date and time
  - File size
  - Full description
  - Option to delete

### Slideshow Mode

1. Navigate to: `http://localhost:8000/slideshow`
2. Images will automatically rotate every 30 seconds
3. The slideshow updates in real-time when images are uploaded or deleted
4. Perfect for:
   - Digital photo frames
   - TV displays
   - Waiting rooms or reception areas

### Deleting Images

1. From the gallery view, hover over an image
2. Click the red trash icon
3. Confirm deletion in the modal dialog
4. The image and its file will be permanently removed

## How It Works

### Data Storage

- Images are stored in the `static/uploads/` directory
- Image metadata is saved in `gallery_data.json` (created automatically)
- Each image gets a unique identifier (UUID) to prevent filename conflicts

### Real-Time Updates

The application uses WebSocket technology (Socket.IO) to push updates to all connected clients:

- When someone uploads an image, all viewers see it immediately
- When someone deletes an image, it disappears from all active sessions
- The slideshow view automatically incorporates new images without manual refresh

### Architecture

```
gallery/
├── app.py                 # Main Flask application
├── requirements.txt       # Python dependencies
├── gallery_data.json      # Image metadata (auto-generated)
├── static/
│   ├── uploads/          # Uploaded image files
│   └── js/               # JavaScript files and styles
└── templates/            # Jinja2 HTML templates
    ├── base.html         # Base template with navbar and styles
    ├── gallery.html      # Main gallery grid view
    ├── upload.html       # Upload form
    ├── image_detail.html # Individual image view
    ├── slideshow.html    # Auto-rotating slideshow
    ├── 404.html          # Not found error page
    └── 500.html          # Server error page
```

## Technologies Used

- **Backend**: Flask 2.3.3 (Python web framework)
- **WebSockets**: Flask-SocketIO (real-time bidirectional communication)
- **Frontend**:
  - Bootstrap 5 (responsive UI framework)
  - jQuery 3.7.1 (JavaScript library)
  - Font Awesome 6.4.0 (icons)
- **Storage**: JSON file-based persistence

## Configuration

You can modify settings in the `Config` class in `app.py`:

```python
class Config:
    SECRET_KEY = 'your-secret-key-change-in-production'
    UPLOAD_FOLDER = 'static/uploads'
    MAX_CONTENT_LENGTH = 16 * 1024 * 1024  # 16MB max file size
    ALLOWED_EXTENSIONS = {'png', 'jpg', 'jpeg', 'gif', 'webp'}
```

**Important**: Change the `SECRET_KEY` before deploying to production!

## API Endpoints

- `GET /` - Main gallery page
- `GET /slideshow` - Slideshow view
- `GET /upload` - Upload form
- `POST /upload` - Handle file upload
- `GET /image/<id>` - View image details
- `POST /delete/<id>` - Delete image
- `GET /api/gallery` - JSON API returning all gallery data

## Troubleshooting

### Port already in use
If port 8000 is already in use, modify the last line in `app.py`:
```python
app.run(debug=True, host='0.0.0.0', port=XXXX)  # Change XXXX to your preferred port
```

### Virtual environment issues
Make sure you've activated the virtual environment before running the app or installing packages.

### File upload fails
- Check that the file is under 16MB
- Verify the file extension is allowed (png, jpg, jpeg, gif, webp)
- Ensure the `static/uploads/` directory exists and is writable

## Limitations

- No user authentication (anyone can upload/delete)
- No database (uses JSON file for metadata)
- No image compression or optimization
- No pagination (all images load at once)
- Not suitable for production use without additional security measures

## Future Enhancements

Potential improvements for this application:

- User authentication and authorization
- Database integration (SQLite, PostgreSQL)
- Image thumbnails and lazy loading
- Pagination for large galleries
- Image editing capabilities
- Search and filtering
- Tags and categories
- Bulk upload
- Image compression
- Download functionality

## License

This project is open source and available for educational purposes.

## Support

For issues or questions, please check the code documentation in `CLAUDE.md` for architecture details.
