# GitHub and LinkedIn publication checklist

## GitHub

1. Extract the project ZIP.
2. Create a new repository called `windows-11-entra-id-admin-recovery` in your own GitHub account. Choose public visibility only after reviewing all evidence.
3. Upload the **contents of the extracted project folder** (not the ZIP itself) and commit.
4. Open the root README in GitHub and click through every numbered chapter.
5. Add repository topics: `windows-11`, `microsoft-entra-id`, `it-support`, `identity-and-access-management`, `troubleshooting`, `home-lab`.

If using Git in the extracted folder, replace YOUR-USERNAME with your own GitHub username and create the empty remote repository first:

```bash
git init
git add .
git commit -m "Document Windows 11 Entra ID administrator access recovery"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/windows-11-entra-id-admin-recovery.git
git push -u origin main
```

## LinkedIn draft

I documented a real Windows 11 administrator access recovery case study from my personal Microsoft Entra ID home lab.

A software installation was blocked by UAC. I investigated local account membership, confirmed the endpoint's Entra join status, reviewed the tenant's device administrator settings, assigned an authorized role, and refreshed the authentication token. I then verified recovery by opening an elevated Command Prompt.

I documented seven troubleshooting stages with original, redacted screenshots, command explanations, validation and security considerations. The original installer is a pending follow-up test.

This project demonstrates practical Windows troubleshooting, identity and access management, cloud support, and technical documentation.

GitHub: [insert your published repository URL]

#ITSupport #MicrosoftEntraID #Windows11 #Azure #HomeLab #CloudEngineering

## Final review

- [ ] Review redacted screenshots before making the repository public.
- [ ] Confirm that no secrets, private identifiers or recovery keys appear.
- [ ] Verify all internal links and images render in GitHub.
- [ ] Retest the original installer and update its recorded status.
- [ ] Review role scope and ongoing administrative need.
- [ ] Replace the LinkedIn placeholder with the published URL.
- [ ] Publish the LinkedIn post only after the repository is available.
