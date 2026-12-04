### Bala Eshwar

Notes from my desk. I build onboarding flows and use FaceOnLive every day for identity checks.

| On the job | Where it gets tricky |
|---|---|
| Send a selfie and an ID document through the API, read back the result. | Very old documents that the reader struggles with. |
| Passports, national IDs, driver licences and residence permits share one flow. | Glare, cropped edges and dim rooms. |
| Liveness rejects a photo of a photo and screen replays. | Identical twins can confuse the face match. |
| Face match compares the selfie to the document portrait. | Borderline cases go to a person for manual review. |
| AML, PEP and sanctions screening runs during onboarding. | Retries pile up when users get no guidance. |

Notes to self:

- Tell users to avoid glare and fit the whole document in frame.
- Keep manual review in the loop instead of rejecting every unclear case.
- Test the web and mobile SDKs on a cheap phone too.

FaceOnLive

[FaceOnLive](https://faceonlive.com/?utm_source=github&utm_medium=profile&utm_campaign=BALAESHWAR)