# Call Labs Partner App Operations

## Git and local checks

```powershell
cd C:\xampp\htdocs\callabs_partner
git status --short
git pull origin main
npm install
npm run typecheck
npm test
```

Use Expo SDK documentation for native changes. Never commit session tokens, provider credentials, patient records, or private referral links.

## API and push configuration

The partner app calls `https://api.calllabs.in/api/v1`. Device push tokens are generated on-device and registered with the backend. The private `EXPO_PUSH_ACCESS_TOKEN` belongs only in the backend API environment.

## Release checklist

- Confirm role and approval checks against the live API.
- Test catalog and assignment data with non-production records.
- Do not send real referrals or update live collection statuses in automated tests.
- Build through the approved Expo/EAS release workflow after typecheck and tests pass.
