# PRODUCT SPECIFICATION: CIPHERPAL
# Version: 1.3
# Status: Co-founder/VC Review Draft
# Theme: Intentional, Secure, Slow Communication

---

## 1. EXECUTIVE SUMMARY
CipherPal is a "Slow Tech" messaging platform designed to revive the art of pen-palling in a digital age. Unlike existing competitors, CipherPal is built on a "Privacy-First" architecture, utilizing End-to-End Encryption (E2EE) to ensure that only the sender and recipient can read the contents of a letter. The app introduces "Cryptographic Signets" as a collectible economy to replace traditional stamps, blending technical lore with social discovery.

---

## 2. TECHNICAL ARCHITECTURE (SECURITY)

### 2.1 End-to-End Encryption (E2EE)
* **Protocol:** Implementation of the Signal Protocol (X3DH Key Agreement and the Double Ratchet Algorithm).
* **Encryption Boundary:** Message bodies and letter titles are encrypted on-device. The server stores only encrypted "blobs."
* **Key Management:** Keys are stored in the device's Secure Enclave/Key-chain. No master keys exist on the server.
* **The "Zero-Knowledge" Guarantee:** The platform provider (CipherPal) cannot access message content under any circumstances.

### 2.2 Metadata & Discovery
* **Plaintext Metadata:** To facilitate "Friend Discovery," user profiles remain plaintext in the database.
    * *Fields:* Username, Interests, Language Proficiency, Bio, and Approximate Region.
* **Privacy Guard:** Users can choose to hide specific metadata fields or use pseudonyms.

### 2.3 Location & Delivery Logic
* **Distance Calculation:** Delivery time is calculated using the Haversine Formula:
    * `d = 2r arcsin(sqrt(sin²((φ₂-φ₁)/2) + cos(φ₁)cos(φ₂)sin²((λ₂-λ₁)/2)))`
* **Fuzzy Location:** To prevent triangulation, the app uses "Fuzzy GPS." The server receives coordinates with a random noise variable (±10km) to obfuscate the user's exact home address.

---

## 3. THE SIGNET SYSTEM (STAMP REPLACEMENT)

### 3.1 Concept: Cryptographic Signets
Replacing traditional paper stamps, "Signets" are digital wax seals used to "lock" a letter. They serve as the primary aesthetic and collectible element of the app.

### 3.2 Acquisition Channels
* **The Marketplace:** Users can purchase "Premium Signets" using real-world currency (In-app purchases). These often feature intricate animations or rare generative art.
* **Time-Limited Events:** Special Signets released during global events (e.g., "The Solstice Signet" or "The Halving Seal") that can only be earned by sending/receiving letters during that window.
* **Location-Based Milestones:** Signets unlocked by communicating with users in specific geographic regions (e.g., "The Silk Road Signet" for connecting a user in China to a user in Italy).
* **Achievement Rewards:** Unlocked by hitting milestones (e.g., "The Centurion" for 100 letters sent).

### 3.3 Thematic Alternatives (Documented for Design Review)
While "Signets" is the lead concept, the following alternatives remain under consideration:
* **Relay Nodes:** Visualizing the letter's journey through digital architectural points.
* **Cipher Encodings:** Collectible visual filters that change how the "encrypted" text looks to the user while the letter is in transit.
* **Frequency Stones:** Minimalist glowing stones that "vibrate" when a letter is close to arriving.

---

## 4. PRODUCT FEATURES

### 4.1 Intentional Delay (Travel Time)
* Messages do not arrive instantly. Travel time is proportional to the physical distance between users.
* Minimum delivery time: 30 minutes.
* Maximum delivery time: 48 hours.

### 4.2 Letter Experience
* **Formatting:** Support for long-form text and markdown.
* **Drafts:** Letters are auto-saved locally to ensure no loss of progress during the "slow" writing process.
* **Text-Only Product Boundary:** CipherPal does not support image uploads, photo attachments, binary file attachments, or media messages. The product is intentionally limited to text-based letters.

### 4.3 Safety & Moderation
* **User-Initiated Reporting:** Since the server cannot read messages, users who receive abusive content must "Grant Decryption Access" for a specific letter when filing a report. This sends the decrypted text to a human moderator.
* **Report Package:** A report contains the decrypted reported letter, sender ID, recipient ID, timestamps, Signet used, delivery metadata, and prior block/report signals. It does not grant access to unrelated letters or future conversation history.
* **Strict Blocking:** Instant, one-way blocking that prevents any further "traveling" letters from that sender from arriving. Blocking also cancels all pending undelivered letters from the blocked sender.
* **Low-Signal Block Feedback:** The blocked sender should not receive detailed feedback explaining whether they were blocked, reported, or ignored. This prevents abusive users from testing recipient defenses.
* **First-Contact Content Guard:** Official clients must perform a local pre-send check before encrypting and sending any first-contact letter. First-contact letters must not contain links, URLs, domain-like web addresses, or email addresses. If this check fails, the letter remains local to the sender's device and is not saved to the server database.
* **Local Check Scope:** The first-contact content guard is a client-side friction measure, not a replacement for moderation. Modified clients may attempt to bypass it, so server-side abuse handling must rely on rate limits, metadata patterns, blocking, reports, and trust scoring.

### 4.4 Rate Limiting & Sending Friction
* **First-Contact Limits:** New or low-trust users can send only a small number of first-contact letters per day. Replying within an existing conversation should have higher limits because mutual conversation is lower risk.
* **Progressive Trust Ramps:** Sending limits increase gradually as an account demonstrates normal behavior, such as account age, completed conversations, healthy reply rates, and low block/report rates.
* **Pending Letter Cap:** Each account has a maximum number of undelivered letters that can be "in transit" at the same time. This reinforces the slow-delivery mechanic and prevents high-volume blasts.
* **Per-Recipient Cooldown:** A sender may have only one unreplied first-contact letter pending for a specific recipient at a time. Additional first-contact attempts to that recipient are blocked until the recipient replies, declines, or the pending letter expires.
* **Signet-Based Friction:** Sending a first-contact letter consumes a Signet or daily free sending allowance. Replies and established conversations can be cheaper or free to avoid punishing genuine pen-pal relationships.
* **Paid Safety Boundary:** Premium Signets and CipherPal Plus must not bypass anti-spam limits. Paid users may receive convenience benefits, but they cannot buy unlimited cold outreach.
* **Discovery Rate Limits:** Profile views, searches, filters, and connection attempts are rate-limited to reduce scraping and automated targeting. Repeated searches by region, language, or interest should trigger progressive cooldowns.
* **New Account Throttles:** Fresh accounts start with conservative discovery and first-contact limits until they build trust or complete verification.

### 4.5 Anti-Spam Product Mechanics
* **Message Requests Inbox:** First letters from strangers arrive in a separate request area rather than the main mailbox. The recipient can accept, decline, block, or report without opening a permanent conversation.
* **Recipient Contact Preferences:** Users can choose who may send first-contact letters: anyone, users with shared interests, users with compatible language settings, users from allowed approximate regions, or no stranger letters.
* **Trust Levels:** The platform maintains account trust tiers that affect discovery reach, first-contact limits, pending letter caps, and cooldown lengths.
* **Positive Trust Signals:** Account age, verified email/phone/device status, completed conversations, healthy reply rates, low block/report rates, and consistent normal sending cadence increase trust.
* **Negative Trust Signals:** High first-contact volume, many ignored letters, repeated declines, high block/report rates, suspicious account clusters, and repeated policy violations decrease trust.
* **Verification Challenges:** Accounts that trigger abuse thresholds may be asked to complete additional verification before sending more first-contact letters or appearing broadly in discovery.
* **Discovery Visibility Controls:** Low-trust or suspicious accounts can be temporarily reduced in discovery rankings or hidden from broad discovery while still preserving existing accepted conversations.
* **Expiration for Unanswered First Contacts:** First-contact letters that receive no response after a defined period expire. Expired first-contact attempts continue to count toward abuse and reply-rate signals.

### 4.6 Behavioral Abuse Detection
* **Metadata-Only Detection:** Because message content is encrypted, abuse detection operates on metadata and behavior patterns rather than server-side content scanning.
* **High-Volume Outreach:** Detect accounts sending too many first-contact letters, especially across many unrelated users.
* **Low-Response Patterns:** Detect accounts whose first-contact letters are frequently ignored, declined, blocked, or reported.
* **Targeting Clusters:** Detect repeated targeting of specific regions, languages, demographics, or interest groups.
* **Burst Patterns:** Detect bursts of similarly sized encrypted messages sent in short windows, especially from new or low-trust accounts.
* **Account Clustering:** Detect groups of accounts sharing suspicious device, IP, network, payment, or signup characteristics.
* **Marketplace Abuse:** Detect suspicious Signet purchasing, gifting loops, chargebacks, and other monetization patterns that may indicate spam operations.
* **Graduated Enforcement:** Enforcement should escalate from cooldowns to reduced discovery visibility, verification prompts, first-contact restrictions, manual review, temporary suspension, and permanent suspension.

---

## 5. MONETIZATION STRATEGY
1.  **Signet Marketplace:** Direct sales of collectible seals.
2.  **Subscription (CipherPal Plus):** Reduced travel times (by 25%) and exclusive monthly Signet drops.
3.  **Gifting:** The ability to buy Signets for your pen pals.

---

## 6. ROADMAP
* **Phase 1 (MVP):** Core E2EE text messaging, Haversine delivery logic, first-contact spam controls, and 10 "Origin" Signets.
* **Phase 2:** Global Discovery engine, "Fuzzy Location" integration, recipient contact preferences, trust tiers, and discovery rate limits.
* **Phase 3:** The Signet Marketplace and Event-driven collection system.
