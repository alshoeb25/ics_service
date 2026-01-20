# Google reCAPTCHA Implementation - Quick Start

## ✅ Implementation Complete

Google reCAPTCHA v3 has been successfully integrated into the admin login panel for enhanced security.

## 🚀 Quick Setup (5 Minutes)

### 1. Get Your Keys (2 minutes)
1. Go to: https://www.google.com/recaptcha/admin
2. Sign in with your Google account
3. Click "Create" (+) button
4. Fill in details:
   - **Label**: Indian Consular Services Admin
   - **Type**: reCAPTCHA v3
   - **Domains**: localhost, 145.223.18.182
5. Click Submit
6. Copy your **Site Key** and **Secret Key**

### 2. Configure Frontend (1 minute)
Edit: `ics_frontend_updated/.env.local`
```
NEXT_PUBLIC_RECAPTCHA_SITE_KEY=paste_your_site_key_here
```

### 3. Configure Backend (1 minute)
Edit: `backend/backend/.env`
```
RECAPTCHA_SECRET_KEY=paste_your_secret_key_here
```

### 4. Restart Services (1 minute)
- Restart Next.js dev server if running
- reCAPTCHA will be active immediately

## 🧪 Test It

Visit: `http://localhost:3000/admin`

**With reCAPTCHA Configured:**
- ✅ "Protected by reCAPTCHA" badge appears at bottom right
- ✅ reCAPTCHA silently analyzes your behavior
- ✅ Form can't be submitted without reCAPTCHA verification
- ✅ Login proceeds if reCAPTCHA score >= 0.5

**Without Keys (Development):**
- ✅ No reCAPTCHA badge visible
- ✅ Form submits normally
- ✅ Verification skipped on backend

## 📁 Files Changed

### Frontend
- ✅ `src/app/admin/page.tsx` - Added reCAPTCHA component
- ✅ `src/lib/php-api-client.ts` - Updated login method
- ✅ `.env.local` - Added site key

### Backend
- ✅ `src/Controllers/AuthController.php` - Added verification
- ✅ `.env` - Added secret key

## 📚 Documentation

- **`RECAPTCHA_SETUP_GUIDE.md`** - Detailed setup instructions & troubleshooting
- **`RECAPTCHA_IMPLEMENTATION_SUMMARY.md`** - Technical implementation details

## 🔒 Security Features

- **Silent verification** - No user interaction needed
- **Score-based detection** - Analyzes user behavior (0.0-1.0 scale)
- **Configurable threshold** - Default 0.5 (adjustable)
- **Error logging** - All attempts logged
- **Development mode** - Can be disabled for testing
- **Production ready** - HTTPS-compatible

## ⚙️ Configuration Options

### Adjust Sensitivity
Edit `backend/backend/src/Controllers/AuthController.php`

In the `verifyRecaptcha()` method:
```php
$minScore = 0.5; // Adjust this value
// 0.3 = stricter (more rejections)
// 0.5 = balanced (default)
// 0.7 = lenient (fewer rejections)
```

### Disable reCAPTCHA
Leave both environment variables empty:
- `NEXT_PUBLIC_RECAPTCHA_SITE_KEY=`
- `RECAPTCHA_SECRET_KEY=`

## 🆘 Troubleshooting

### reCAPTCHA widget not appearing
- [ ] Check `NEXT_PUBLIC_RECAPTCHA_SITE_KEY` is set correctly
- [ ] Verify domain is registered in Google reCAPTCHA console
- [ ] Check browser console for JavaScript errors

### "reCAPTCHA verification failed"
- [ ] Check `RECAPTCHA_SECRET_KEY` is set correctly
- [ ] Verify secret key matches your registered domain
- [ ] Check backend error logs for network issues

### Login works without reCAPTCHA
- [ ] Keys might not be configured (expected in development)
- [ ] Add keys to `.env.local` and `.env` for production

## 📋 Test Credentials

Once configured, you can test with superadmin account:
- **Officer ID**: superadmin
- **Password**: SuperAdmin@123
- **OTP**: 000000

## 🎯 Next Steps

1. ✅ Get your reCAPTCHA keys from Google
2. ✅ Add keys to environment files
3. ✅ Restart your dev servers
4. ✅ Test admin login at `/admin`
5. ✅ Deploy to production with HTTPS

## 📖 For More Details

- Full setup guide: `RECAPTCHA_SETUP_GUIDE.md`
- Implementation details: `RECAPTCHA_IMPLEMENTATION_SUMMARY.md`
- Google docs: https://developers.google.com/recaptcha/docs/v3

## ✨ Features

- ✅ Silent verification (v3)
- ✅ Invisible to users (no challenge)
- ✅ Score-based detection
- ✅ Dark theme match
- ✅ Error handling
- ✅ Comprehensive logging
- ✅ Development mode support
- ✅ Production ready

---

**Status**: ✅ Ready for deployment

Need help? Check the full setup guide in `RECAPTCHA_SETUP_GUIDE.md`
