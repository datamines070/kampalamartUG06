
## NEW Render service - do this exactly
1. Render dashboard -> New + -> **Web Service** (NOT Static Site - a Static Site cannot run the server, so nothing syncs).
2. Connect your NEW GitHub repo, branch main.
3. Environment: **Python**
4. Build Command: **pip install -r requirements.txt**
5. Start Command: **python server.py**
7. Create Web Service -> Manual Deploy -> wait for **Live**.

## v13.3 - approval, chat and notifications now go through the server
- **Approve** in Owner Panel now calls the server directly. The seller sees the product live in their own products within seconds, and gets a bell notification "Your product is now live!".
- **Chat** messages now go to the server at send time. The other person receives them instantly (no refresh) and gets a bell notification.
- **Send notification** (bottom of Owner Panel) now goes to the server. Every user gets a toast + a bell notification.
- **Reject** also notifies the seller. The owner still gets a bell notification for every new product to approve.

## How you KNOW the server is working
- Open Owner Panel. Scroll to the BOTTOM. You will see a **Server button**:
  - **GREEN "Server Connected"** = the server is running. Every change reaches all phones.
  - **RED "Server OFFLINE - tap for fix"** = the server is NOT running. Tap it for the fix.
- The button checks the server every 3 seconds. If you fix Render, it turns green by itself - no reinstall.
- In the same bottom area is **Send notification to ALL users**: type a message, tap Send to everyone. Every user gets it instantly (toast + bell).

## If the button stays RED
- You picked Static Site, or the Start Command is wrong, or the deploy failed. Delete that service and make a NEW **Web Service** with the settings above. Do NOT add any Environment Variables.

## Test checklist (2 phones / 2 browsers)
1. Phone A: add a product -> Phone B sees it in ~2 seconds, no refresh.
2. Phone A: approve a product -> seller phone gets the bell.
3. Phone A: delete a product -> it is gone on Phone B, and stays gone after refresh.
4. Owner Panel -> Payments Settings -> change a number -> it changes on the other phone.
5. Chat: send a message -> the other phone gets it in ~1-2 seconds.
