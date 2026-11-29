# Remaining work

- [x] Show available customer names, phone, ID and balance on the official card without changing financial operations; overlay checked at mobile/desktop sizes with sample data. Public lookup does not return national ID, so it shows a dash there; signed-in verification remains pending.
- [x] Add agent-only signup, private KYC (ID number, front/back ID photos, selfie reviewed by admin), pending approval and admin review.
- [ ] Verify KYC submission and admin approval end-to-end; requires applicant and admin sign-in in the preview because no account matches the requesting user.
- [x] Replace old card visuals throughout the system with the supplied official artwork, keeping existing operations unchanged; public mobile/desktop displays and six NFC/payment-rule tests pass.
- [ ] Verify the redesigned Agent Dashboard with a real signed-in agent; blocked because no session matches the requesting user, so an agent must sign in through the preview.
- [x] Add a successful NFC-read chime and display the supplied card in the shared scanner; automated NFC feedback tests pass.
- [ ] Homepage NFC balance lookup and customer activity page using the supplied card image.
- [ ] Admin stock editing, agent funding, and cardholder ID.
- [ ] Agent balance dashboard and card registration with ID.
- [ ] Merchant amount payments and stock-aware shopping.
- [ ] Verify public and signed-in flows.
