# Admin workflow without source edits

- Add game titles and supported modes in Admin > Games.
- Create event listings in Admin > Tournaments.
- Create individual matches, choose Solo/Duo/Squad, set team entry mode, slot count, date and time in Admin > Match Control.
- Select a match to edit its room details in the local preview.
- Publish offers and general notices in Admin > Announcements & Offers.
- Edit FAQs, Help Centre copy, contact details and leaderboard preview data from their respective Admin sections.

The browser preview stores data in localStorage on the current device. For production, Firebase Authentication, Firestore rules, server-side admin authorization, Cloud Functions and push messaging must be implemented and tested. Admin preview is not protected and must not be exposed publicly.

