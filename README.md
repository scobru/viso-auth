# viso-auth

Sign-in credentials for Freenet apps, checked offline. A
[Viso](https://github.com/scobru/viso) persona delegates an app key for one app
(`wd1.` certificate), and proves it is a person with an anonymous PoH badge
(`poh:github`, `poh:google`) or a Freenet ghostkey. `Credential::check` verifies
all of it with no network access and no clock, so contracts can run it too.

## Revoked app keys

A persona can revoke an app key in Viso ("Authorized apps"). `Credential::check`
and `owner_app_key` cannot see that: they read only the credential, so **they
still accept a revoked one**. The app has to pass the revocation in:

```rust
// persona, app key, and the `ts` and `sig` of the persona's `revoked:<app key hex>` slot
let rev = Revocation { persona, app_key, ts, sig };
rev.check()?; // the persona's signature: always, before storing or using it
if rev.voids(&cred.persona, &cred.cert) { /* drop the write */ }
```

`voids` is true when `cert.ts <= revocation.ts`, for the same persona and app
key. A newer sign-in with the same key is valid again.

- **In the web app**, get `ts` and `sig` from the persona's Viso contract
  (`revoked_app_keys` in viso-client, `revokedAppKeys` in viso-js) and hide void writes.
- **In the contract**, accept revocations as updates, keep the newest per persona
  and app key in the state, summaries and deltas, and drop void writes on every
  merge and validation. This changes the contract's code, so its address: plan a migration.
- Check the site owner's certificate the same way.
- Compare the certificate's time, not the write's: the key holder can backdate a
  write. So the user's own earlier writes under that certificate go too.

The full rule is in Viso's
[dapp-integration.md, "Honouring revocations"](https://github.com/scobru/viso/blob/main/docs/dapp-integration.md#honouring-revocations).

Used by freewiki and fedlink. The `fixtures` feature has a throwaway issuer for tests.

AGPL-3.0-or-later (it builds on `viso-core`).
