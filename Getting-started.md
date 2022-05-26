1. Install `nodejs` and `npm` if not installed already
2. Clone repository `git clone (...)`
3. Switch to 'develop' branch (create a new branch from this branch either for your own tests, or address specific issues (include issue number on the new branch name if that is the case))
4. Run `npm install`
5. Start the program with `node start` or `node index.js`  
_At this point you need an extra phone number to send messages from that number to yours. You can get one free with chat functionality included by creating a free account on [landbot](https://landbot.io/)_ 
6. After the QR code shows on the terminal, use your own whatsapp to scan it and link your phone number account
7. Send a message from the test phone number to yours
8. In the terminal you should now see your test phone number chat id
9. Copy the id and stop the program
10. Replace the value of 'devChat' (line 18 of index.js) with your id
11. Restart the app (tip: change the console.log on line 37 from 'message.chatId' to 'message' to see all of the data received from an incoming message)  
12. Rescan the QR code (unfortunately this must done everytime the program restarts, still working on a workaround)

