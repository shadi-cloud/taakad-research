# Methodology: how a weekly catalog issue is produced

Each issue covers a collection window of about one week. The same steps run every time.

## 1. Sources

Only warnings published by a government agency or a financial regulator are used. Nothing is taken from social media posts, user reports or commercial blocklists.

| Country | Source | What it publishes |
|---|---|---|
| Türkiye | USOM, national cyber incident response centre | Malicious domains, classified by type. Only phishing (general and banking) entries are used. |
| United Kingdom | Financial Conduct Authority (FCA) | Unauthorised firms and clones of authorised firms, with their websites and phone numbers |
| Netherlands | AFM | Suspected boiler rooms |
| Luxembourg | CSSF | Warnings about fraudulent websites and impersonation of local firms |
| Belgium | FSMA | Fake lenders and fraudulent trading platforms |
| France | Assurance Banque Epargne Info Service (ACPR, AMF, Banque de France) | Blacklist of unauthorised sites |
| Italy | CONSOB | Websites blocked by order of the regulator |
| Norway | Finanstilsynet | Its own warnings, and a register that republishes warnings from other European regulators (FINMA, HCMC, CNMV and others) |
| Spain, Germany, Sweden, United States | INCIBE, Verbraucherzentrale, Swedish Police, FTC | Consumer alerts that describe new scam patterns (used for frames, not for indicators) |
| Arab region | Central banks and regulators (for example the Central Bank of Jordan) | Read every issue; included when they publish something new |

Every source is read in every issue, including the ones that usually have nothing new. A source is never skipped to save time.

## 2. Collection and transfer checks

* Data is collected from each official site in the browser. For large lists (USOM publishes about a thousand new domains a week), the list is compressed for transfer and verified with a checksum on both sides before it is used.
* **Continuity is measured.** The first new record of an issue must follow the last record of the previous issue, so that no gap opens between weeks.
* Every row is validated and normalised by the same code the production server uses (domains lower cased and reduced to their registrable form, phone numbers converted to international format), then deduplicated against everything already in the database.

## 3. Deliberate exclusions

An indicator in the database makes the app tell a user "this is a scam". A wrong entry therefore causes real harm. Items are **held for a human decision** and usually excluded when:

* the domain looks like legitimate infrastructure (for example a public blockchain test network endpoint, or a bank's real booking page hosted by a third party);
* a phone number looks like the real switchboard of a building or a company that a scammer has merely copied;
* a phone number is written without a country code or in a malformed way, so it could never match correctly;
* the entity named is a large legitimate firm that is being impersonated, not the scammer itself.

In issue 21, for example, six such items were held and then excluded.

## 4. Writing new frames

A frame is written only when a pattern seen in the week is **not already covered** by the catalog. Before writing, the catalog is searched for overlap. Each frame has the same four parts:

1. what the victim sees (the message, the page, the call);
2. what actually happens behind it;
3. the decisive signal that makes the verdict certain;
4. the safe action the user should take.

Frames are written in Arabic for the user facing explanation, and each one cites the official source and date it came from.

## 5. Placing frames for retrieval

A script splits the catalog into the segments used by the retrieval engine (country files, check type engines, scam patterns). Every new frame must be placed in at least one country segment, and a verification script confirms that no line of the catalog is left uncovered.

## 6. Tests and release

* The full automated test suite (839 tests at the time of issue 21) must pass before a change is committed.
* The catalog is pinned by checksum. The server refuses to start with a catalog that does not match its pinned version.
* After deployment, the number of rows actually inserted into the database is compared with the number expected. For issue 21: 822 expected, 822 inserted, 15,059 official indicators in total.

## 7. Measured and not measured

Every issue ends with an explicit list of what was measured and what was not. For example, the effect of the new frames of issues 17 to 21 on the golden set has **not** yet been measured (see [EVALUATION.md](EVALUATION.md)).
