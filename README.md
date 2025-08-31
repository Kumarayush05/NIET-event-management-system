# NIET EVENT'S - Event Management System

A comprehensive event management system built for Noida Institute of Engineering & Technology (NIET), Greater Noida.

## Features

### Frontend Features
- **Responsive Design**: Optimized for mobile, tablet, and desktop
- **User Authentication**: Secure login and registration system
- **Event Management**: Browse, search, and register for events
- **Real-time Filtering**: Search events by keyword or date
- **Interactive UI**: Smooth animations and micro-interactions
- **Admin Dashboard**: Complete event management for administrators

### Core Functionality
- **Event Listings**: Beautiful card-based event display
- **User Registration**: Secure user account creation
- **Event Registration**: Easy event signup process
- **Search & Filter**: Find events by keywords or dates
- **Admin Panel**: Create, edit, and delete events
- **Registration Management**: View and manage event registrations

## Technology Stack

- **Frontend**: HTML5, CSS3, JavaScript (ES6+)
- **Styling**: Custom CSS with Flexbox and Grid
- **Icons**: Font Awesome
- **Fonts**: Google Fonts (Inter)
- **Data Storage**: Local Storage (simulating database)

## Setup Instructions

Since this is a frontend-focused implementation using local storage for data persistence, you can run it directly in any web browser or serve it using a simple HTTP server.

### Option 1: Direct Browser Opening
1. Clone or download the project files
2. Open `index.html` in any modern web browser
3. The application will work with full functionality

### Option 2: Using a Local Server (Recommended)
1. Ensure you have Node.js installed
2. Install a simple HTTP server:
   ```bash
   npm install -g http-server
   ```
3. Navigate to the project directory
4. Run the server:
   ```bash
   http-server
   ```
5. Open your browser and go to `http://localhost:8080`

### Option 3: Using Python (Alternative)
1. Navigate to the project directory
2. Run Python's built-in server:
   ```bash
   # Python 3
   python -m http.server 8000
   
   # Python 2
   python -m SimpleHTTPServer 8000
   ```
3. Open your browser and go to `http://localhost:8000`

## Default Admin Account

- **Email**: admin@niet.co.in
- **Password**: admin123

## Project Structure

```
NIET-Events/
├── index.html                 # Main HTML file
├── css/
│   └── styles.css            # All styling
├── js/
│   ├── database.js           # Data management (Local Storage)
│   ├── auth.js               # Authentication logic
│   ├── events.js             # Event management
│   ├── admin.js              # Admin functionality
│   └── main.js               # Main application controller
├── assets/                   # Images and other assets
└── README.md                 # This file
```

## Usage Guide

### For Students/Users:
1. **Browse Events**: Visit the homepage to see featured events
2. **Register**: Create an account using the Register button
3. **Find Events**: Use the Events page to search and filter
4. **Sign Up**: Register for events you're interested in
5. **Contact**: Use the Contact page for inquiries

### For Administrators:
1. **Login**: Use the admin credentials to access admin features
2. **Manage Events**: Create, edit, or delete events from the Admin dashboard
3. **View Registrations**: Check who has registered for each event
4. **Monitor Stats**: Track total events, users, and registrations

## Features in Detail

### Authentication System
- Secure login/register forms with validation
- Session management using local storage
- Role-based access control (admin/user)
- Form validation with real-time feedback

### Event Management
- Create events with title, description, date, venue, and capacity
- Upload event images or use default placeholders
- Real-time registration tracking
- Automatic capacity management

### Search and Filtering
- Live search across event titles, descriptions, and venues
- Date-based filtering
- Instant results with smooth animations

### Responsive Design
- Mobile-first design approach
- Adaptive layouts for all screen sizes
- Touch-friendly interface elements
- Hamburger menu for mobile navigation

## Customization

### Styling
- Modify `css/styles.css` to change colors, fonts, or layouts
- Current color scheme uses NIET's blue theme
- Easy to customize CSS custom properties

### Content
- Update event data in `js/database.js`
- Modify contact information in the Contact page
- Change social media links in the footer

### Functionality
- Extend database schema in `js/database.js`
- Add new features in respective module files
- Maintain clean separation of concerns

## Social Media Integration

The footer includes links to NIET's official social media accounts:
- **Instagram**: @nietgreaternoida
- **Facebook**: NIET.Gr.Noida

## Browser Compatibility

- Chrome 60+
- Firefox 55+
- Safari 12+
- Edge 79+

## Future Enhancements

### Backend Integration (When Available)
- Replace local storage with actual PHP/MySQL backend
- Implement secure password hashing
- Add email notifications for registrations
- File upload functionality for event images

### Additional Features
- Calendar view for events
- PDF generation for registration certificates
- Email reminders for upcoming events
- Payment integration for paid events
- QR code generation for event tickets

## Contributing

This project follows clean coding standards:
- Modular JavaScript architecture
- Semantic HTML structure
- Mobile-first CSS approach
- Comprehensive commenting

## License

This project is created for Noida Institute of Engineering & Technology (NIET), Greater Noida.

## Contact

For technical support or questions about this system, please contact the NIET IT department.

---

Built with ❤️ for the NIET community