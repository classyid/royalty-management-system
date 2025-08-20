# Royalty Management System

Sistem Manajemen Royalti Penulis adalah aplikasi web yang dirancang untuk mengelola data royalti penulis buku dengan keamanan tinggi menggunakan autentikasi OTP melalui WhatsApp.

## Features

- **Autentikasi OTP WhatsApp**: Login aman menggunakan kode OTP yang dikirim via WhatsApp
- **Role-based Access**: Sistem role Admin dan Penulis dengan hak akses berbeda
- **Real-time Data**: Integrasi dengan API Royalti untuk data real-time
- **Responsive Design**: Antarmuka yang responsif untuk desktop dan mobile
- **Session Management**: Pengelolaan session yang aman dengan timeout otomatis
- **Export Data**: Export data royalti ke format CSV untuk Admin
- **Rate Limiting**: Proteksi spam dengan rate limiting pada pengiriman OTP

## Tech Stack

### Frontend
- **HTML5**: Struktur halaman modern
- **CSS3**: Styling dengan gradient dan glassmorphism effect
- **Vanilla JavaScript**: Interaksi dinamis tanpa framework tambahan
- **Responsive Grid**: Layout yang adaptif untuk berbagai ukuran layar

### Backend
- **PHP 7.4+**: Server-side logic
- **Session Management**: Native PHP sessions untuk state management
- **RESTful API Integration**: Komunikasi dengan Royalty API dan WhatsApp API

### External APIs
- **Royalty API**: Endpoint untuk data royalti dengan API key authentication
- **WhatsApp API**: Pengiriman OTP melalui WhatsApp (tanpa API key)

## Installation

### Prerequisites
- PHP 7.4 atau lebih tinggi
- Web server (Apache/Nginx)
- cURL extension enabled
- Session support enabled

### Setup

1. **Clone repository**
   ```bash
   git clone https://github.com/classyid/royalty-management-system.git
   cd royalty-management-system
   ```

2. **Configure API endpoints**
   Edit `config.php`:
   ```php
   return [
       'api' => [
           'base_url' => 'http://your-royalty-api-server:5588',
           'api_key' => 'APIKEY'
       ],
       'whatsapp' => [
           'base_url' => 'http://your-whatsapp-api-server:5000'
       ]
   ];
   ```

3. **Set up web server**
   - Ensure `.htaccess` is enabled for Apache
   - Set document root to project directory
   - Configure PHP session storage

4. **Configure admin numbers**
   Update admin phone numbers in `config.php`:
   ```php
   'admin' => [
       'numbers' => ['6281241314446'] // Add admin phone numbers
   ]
   ```

## API Dependencies

### Royalty API
Required endpoints:
- `GET /api/royalti/rekap` - Get summary statistics
- `GET /api/royalti/cek?phone={phone}` - Check royalty by phone
- `GET /api/royalti/all` - Get all royalty data (Admin only)

Authentication: `X-API-Key` header required

### WhatsApp API
Required endpoints:
- `POST /api/send-message` - Send text message

Request format:
```json
{
  "phone": "6281234567890",
  "message": "Your OTP message"
}
```

## Usage

### For Authors (Penulis)
1. Enter registered phone number
2. Receive OTP via WhatsApp
3. Enter 6-digit OTP code
4. View personal royalty data

### For Administrators
1. Login with admin phone number
2. Access all authors' royalty data
3. Search by phone number
4. Update payment status
5. Export data to CSV

## Security Features

- **OTP Verification**: 6-digit codes with 5-minute expiration
- **Rate Limiting**: Prevents OTP spam (1 request per minute per IP)
- **Session Timeout**: Automatic logout after 1 hour of inactivity
- **Input Validation**: Phone number normalization and validation
- **CSRF Protection**: Secure form handling
- **API Key Authentication**: Secure communication with Royalty API

## File Structure

```
royalty-management-system/
├── config.php          # Configuration settings
├── auth.php            # Authentication handler
├── api.php             # API communication handler
├── index.html          # Main application interface
├── .htaccess           # Web server configuration
└── README.md           # Project documentation
```

## Configuration Options

### Security Settings
```php
'security' => [
    'session_timeout' => 3600,     // 1 hour
    'max_otp_attempts' => 3,       // Maximum wrong OTP attempts
    'rate_limit_minutes' => 1      // OTP request rate limit
]
```

### OTP Settings
```php
'otp' => [
    'expire_minutes' => 5          // OTP expiration time
]
```

## Error Handling

The system includes comprehensive error handling:
- API connection failures
- Invalid phone numbers
- Expired or invalid OTP codes
- Session timeouts
- Rate limit violations

## Browser Support

- Chrome 70+
- Firefox 65+
- Safari 12+
- Edge 79+

## Development

### Debug Mode
Enable debug mode by setting `debugMode = true` in JavaScript for development:
- Console logging of API calls
- Visual debug panel
- Request/response inspection

### Local Development
1. Use PHP built-in server:
   ```bash
   php -S localhost:8000
   ```
2. Access application at `http://localhost:8000`

## Production Deployment

### Security Checklist
- [ ] Set `debugMode = false` in JavaScript
- [ ] Use HTTPS in production
- [ ] Configure proper session storage
- [ ] Set secure API endpoints
- [ ] Enable proper error logging
- [ ] Configure rate limiting
- [ ] Set appropriate session timeout

### Performance Optimization
- Enable gzip compression
- Configure caching headers
- Optimize images and assets
- Use CDN for static files

## Contributing

1. Fork the repository
2. Create feature branch (`git checkout -b feature/amazing-feature`)
3. Commit changes (`git commit -m 'Add amazing feature'`)
4. Push to branch (`git push origin feature/amazing-feature`)
5. Open Pull Request

## License

This project is licensed under the MIT License - see the LICENSE file for details.

## Support

For support and questions:
- Create an issue in GitHub repository
- Check existing documentation
- Review error logs for troubleshooting

## Changelog

### Version 1.0.0
- Initial release
- OTP authentication via WhatsApp
- Role-based access control
- Responsive design
- CSV export functionality
- Session management

---

**Cakrawala Satria Mandiri** - Royalty Management System
