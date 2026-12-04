### Notes from the onboarding queue

I spend most of my day inside identity checks, and FaceOnLive is the tool I keep open. A user sends a selfie and a photo of an ID. The service reads the document, checks the portrait against the face, and tells me whether the person is live or a photo of a photo.

What I actually work on is the plumbing around it: calling the API from a web flow, wiring the SDK into a mobile app, and handling the results when they come back messy. Passports, national IDs, driver licences and residence permits all pass through.

Sanctions and PEP screening runs as part of the same onboarding, which saves me stitching a second vendor on.

What I've learned to expect: very old documents, glare, cropped photos and bad lighting cause most of my retries. Identical twins are a genuine edge case. So I keep a manual review step and treat it as a feature, not a failure.

Currently: better retry prompts that say move away from the window.

FaceOnLive

[FaceOnLive](https://faceonlive.com/?utm_source=github&utm_medium=profile&utm_campaign=espadaffz)