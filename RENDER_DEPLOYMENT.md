# Deploy to Render - Free Hosting Guide

## Quick Start

1. **Push your code to GitHub**
   ```bash
   git add .
   git commit -m "Add Render configuration"
   git push origin main
   ```

2. **Create a Render account**
   - Go to https://render.com
   - Sign up with your GitHub account (easiest option)

3. **Deploy your app**
   - Click "New +" button → "Web Service"
   - Connect your GitHub repository
   - Render will auto-detect the `render.yaml` file

4. **Set Environment Variables**
   In the Render dashboard, add these environment variables:
   - `WEAVIATE_URL` - Your Weaviate instance URL
   - `WEAVIATE_API_KEY` - Your Weaviate API key
   - `OPENAI_API_KEY` - Your OpenAI API key

5. **Deploy**
   - Click "Create Web Service"
   - Render will automatically build and deploy your app
   - You'll get a free URL like: `https://your-app-name.onrender.com`

## Important Notes

### Free Tier Limitations
- Your app will spin down after 15 minutes of inactivity
- First request after spin-down takes ~30 seconds to wake up
- 750 free hours per month (essentially unlimited for one app)

### Files Included
Your repository now has:
- `render.yaml` - Render configuration file
- `Procfile` - Already exists (defines start command)
- `requirements.txt` - Already exists (Python dependencies)

### Auto-Deploy
Once connected, Render will automatically deploy whenever you push to your main branch.

## Sharing Your App

After deployment, you'll get a public URL that anyone can use:
```
https://your-app-name.onrender.com
```

Just share this link with anyone who needs access!

## Troubleshooting

### Build fails
- Check the build logs in Render dashboard
- Verify all dependencies are in `requirements.txt`

### App crashes on startup
- Check environment variables are set correctly
- Review application logs in Render dashboard

### Slow first response
- This is normal for free tier (cold start)
- App wakes up in ~30 seconds after inactivity

## Alternative: Keep App Always On

If you need the app to never sleep, consider:
1. **Upgrading to Render's paid tier** ($7/month)
2. **Using a cron job** to ping your app every 10 minutes (free services like cron-job.org)
3. **Switching to Fly.io** (free tier doesn't spin down)

## Next Steps

1. Commit the new `render.yaml` file
2. Push to GitHub
3. Sign up on Render
4. Connect your repository
5. Add environment variables
6. Deploy!

Your app will be live and accessible to everyone in about 5 minutes!
