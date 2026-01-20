# Google reCAPTCHA Setup Guide

## Overview
This guide explains how to set up Google reCAPTCHA v3 for the admin login panel to protect against automated attacks and brute-force attempts.

## What is reCAPTCHA v3?
Google reCAPTCHA v3 is an invisible verification service that analyzes user behavior to determine if they're human. Unlike reCAPTCHA v2, it doesn't require the user to complete any puzzles or challenges - it works silently in the background.

## Prerequisites
- Google account (Gmail account works fine)
- Access to [Google reCAPTCHA Admin Console](https://www.google.com/recaptcha/admin)

## Step 1: Get reCAPTCHA Keys

1. Go to https://www.google.com/recaptcha/admin
2. Sign in with your Google account
3. Click the **"+" (Create)** button to create a new site
4. Fill in the form:
   - **Label**: `Indian Consular Services - Admin Panel` (or your choice)
   - **reCAPTCHA type**: Select `reCAPTCHA v3`
   - **Domains**: Add your domains:
     - `localhost` (for development)
     - `145.223.18.182` (for production VPS)
     - Any other domains you use
5. Accept the terms and click **Submit**

6. You'll get two keys:
   - **Site Key** (public, safe to expose in frontend)
   - **Secret Key** (private, keep on backend only!)

## Step 2: Configure Frontend (.env.local)

1. Open `ics_frontend_updated/.env.local`
2. Add your site key:
   ```dotenv
   NEXT_PUBLIC_RECAPTCHA_SITE_KEY=YOUR_SITE_KEY_HERE
   ```
3. Save the file
4. Restart the Next.js development server if it's running

Example:
```dotenv
NEXT_PUBLIC_RECAPTCHA_SITE_KEY=6LeIxAcTAAAAAJcZVRqyHh71UMIEGNQ_MXjiZKhI
```

## Step 3: Configure Backend (.env)

1. Open `backend/backend/.env`
2. Add your secret key:
   ```dotenv
   RECAPTCHA_SECRET_KEY=YOUR_SECRET_KEY_HERE
   ```
3. Save the file
4. Restart your PHP backend if needed

Example:
```dotenv
RECAPTCHA_SECRET_KEY=6LeIxAcTAAAAAGG-vFI1TnRWxMZNFuojJ4WIyWUj
```

## Step 4: Testing

### Development Mode (Without reCAPTCHA)
If you don't configure the keys:
- Frontend: reCAPTCHA widget won't render
- Backend: reCAPTCHA verification will be skipped
- Admin login will work normally

This is useful during development without actual reCAPTCHA keys.

### Production Mode (With reCAPTCHA)
1. Visit the admin login page: `http://localhost:3000/admin`
2. Enter admin credentials
3. You should see the "Protected by reCAPTCHA" badge at the bottom right
4. Submit the form - the reCAPTCHA token will be verified on the backend
5. If verification fails, you'll see an error message

## How It Works

### Frontend Flow
1. User fills in admin credentials (email/username and password)
2. reCAPTCHA component silently collects user behavior data
3. When user clicks "Continue", the reCAPTCHA token is obtained
4. Token is sent to backend along with credentials

### Backend Flow
1. Backend receives the reCAPTCHA token
2. Backend calls Google's reCAPTCHA verification API
3. Google returns a score (0.0 to 1.0):
   - **1.0**: Definitely human
   - **0.0**: Definitely robot
   - **0.5**: Default threshold in code
4. If score < 0.5, login is rejected with "Suspicious activity detected"
5. If verification passes, normal authentication proceeds

## Troubleshooting

### "reCAPTCHA verification failed"
- Check that `RECAPTCHA_SECRET_KEY` is correctly set in `.env`
- Verify the secret key matches your registered domain
- Check PHP error logs for network errors

### reCAPTCHA widget doesn't appear
- Check that `NEXT_PUBLIC_RECAPTCHA_SITE_KEY` is set in `.env.local`
- Verify the site key is correct
- Check browser console for JavaScript errors
- Make sure the domain is registered in Google reCAPTCHA console

### "Invalid reCAPTCHA response"
- The token might have expired (tokens are valid for 2 minutes)
- Try submitting the form again
- Check that your backend can reach Google's API (firewall/proxy issues)

### How to disable reCAPTCHA
- **Frontend**: Leave `NEXT_PUBLIC_RECAPTCHA_SITE_KEY` empty or unset
- **Backend**: Leave `RECAPTCHA_SECRET_KEY` empty or unset
- The system will work without reCAPTCHA verification

## Production Considerations

1. **Always use HTTPS** in production - reCAPTCHA requires secure connections
2. **Keep secret key private** - Never expose it in frontend code
3. **Monitor reCAPTCHA analytics** in Google Admin Console to detect attacks
4. **Adjust score threshold** if needed:
   - Set `$minScore = 0.3;` in AuthController.php for stricter checks
   - Set `$minScore = 0.7;` for more lenient checks
5. **Enable logging** to track failed verification attempts

## Security Best Practices

1. ✅ Store secret key in `.env` (not in code)
2. ✅ Use HTTPS in production
3. ✅ Monitor login attempts and reCAPTCHA scores
4. ✅ Keep reCAPTCHA keys in Google console secure
5. ✅ Rotate keys periodically if compromised
6. ❌ Don't expose secret key in frontend code
7. ❌ Don't commit `.env` files to version control

## Additional Resources

- [Google reCAPTCHA Documentation](https://developers.google.com/recaptcha/docs)
- [reCAPTCHA v3 Implementation Guide](https://developers.google.com/recaptcha/docs/v3)
- [Admin Console](https://www.google.com/recaptcha/admin)

## Support

For issues or questions:
1. Check the troubleshooting section above
2. Review PHP error logs: `backend/backend/logs/`
3. Check browser console for JavaScript errors (F12)
4. Verify domain is registered in reCAPTCHA admin console
