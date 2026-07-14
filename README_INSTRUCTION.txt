INSTRUCTION TO RUN THE WEBSITE LOCALLY

1. First, make sure you have Node.js installed on your computer.
   If not, download and install it from https://nodejs.org/

2. Open Command Prompt (cmd) or PowerShell

3. Navigate to the invitation website directory:
   cd "C:\Invitation\sacred-home-invites-main"

4. Install the required dependencies:
   npm install

5. Start the development server:
   npm run dev

6. Open your web browser and go to:
   http://localhost:5173

   You should see the invitation website with the modified gallery section.

   The gallery now has a "Visit Us to Unlock Photos" button instead of showing the photos directly.
   When you click the button, it will reveal the photos.

7. To stop the server, press Ctrl+C in the command prompt.

MODIFICATIONS MADE:

1. Modified the Gallery component in:
   C:\Invitation\sacred-home-invites-main\src\components\invite\InvitationCard.tsx

   - Removed the photo click functionality
   - Added a "Visit Us to Unlock Photos" button
   - Photos are now hidden until the button is clicked

2. The gallery configuration remains in:
   C:\Invitation\sacred-home-invites-main\src\config\invitationData.ts

   You can add real images by:
   - Adding image files to the public/images folder
   - Updating the gallery array with the correct paths and captions