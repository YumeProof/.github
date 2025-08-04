# YumeProof
> Prove that the image you took is a real image using your mobile device

<center><img src="https://avatars.githubusercontent.com/u/221645550?s=200&v=4"></img></center>

It is impossible to count the number of images/pictures that we see every day, whether it is through messaging applications or social media applications. With the existence of AI, Deepfakes, and even skilled image-editors, it has become increasingly difficult for the general public to determine whether an image is real or not, which causes a wide range of issues.

## Example Scenario
With the rise of AI, even "vibe-editors" can edit and polish images in high quality easily using natural language. On one hand, it allows more creative freedom and will enable people (who otherwise cannot) to unleash their imagination with the assistance of AI. On the other hand, AI-related deepfakes have become so commonplace that they have become the norm in our everyday social media. Imagine a case where the scammer stole an invoice or a receipt, edits it, and sends it to someone else to bill, who unknowingly bills them because they did not realize it was, in fact, an edited image?

## Solution

**YumeProof** is a Hackathon Proof-of-Concept Android Mobile Application for <a href="https://lu.ma/6d0xwfqw">IOTA Blockchain Hackathon</a> that aims to tackle this particular problem by:

### Proof-Of-Real-Device

Using <a href="https://cloud.google.com/confidential-computing/confidential-vm/docs/confidential-vm-overview">Google Confidential VM</a>'s Trusted Executive Environment, a verifiable backend system integrating with <a href="https://developer.android.com/google/play/integrity">Google Play Integrity API</a> is set up. Once a new device is set up, it generates a DID on the IOTA Blockchain using the <a href="https://docs.iota.org/developer/iota-identity/">IOTA Identity</a> framework to identify itself uniquely. The device will authenticate itself by interacting with Google's API and our backend system. Once our backend system has received approval from <a href="https://developer.android.com/google/play/integrity">Google Play Integrity API</a>, the DID associated with our unique backend system running in TEE will issue Verifiable Credentials that verify that the device is a real device running our application using IOTA Identity.

### Proof-Of-Real-Image

With the device authenticated using verifiable credentials, the user can now take a picture within our application, which will be hashed (including their metadata) using their device-specific private key tied to their DID, which is not extractable due to it being stored within Android Keystore. Here <a href="https://docs.iota.org/developer/iota-notarization/">IOTA Notarization</a> is used to notarize the existence of the image permanently on chain using the Locked Notarization method. Since the device-related DID is authenticated, we can safely conclude that any image that is signed with the private key related to this particular DID is real as well.

To enable the project to sustain and develop long-term, the project will also incorporate monetization mechanisms. The users can purchase "Notarization Credits" in the form of <a href="https://docs.iota.org/developer/standards/closed-loop-token">IOTA Closed Loop Tokens</a>. We will allow users who spend credits to have their Notarization data object indexed by our Main Smart Contract, which would allow them to verify the authenticity of an image easily.

To ensure better UX, <a href="https://www.iota.org/products/gas-station">IOTA Gas Station</a> is used to sponsor gas fees for the users so as to abstract away the blockchain interaction UX, and make them use the application without having to be familiar with Blockchain at all, while benefiting from the benefits Blockchain provides.

### Verification

Anyone, regardless of whether they have the mobile application installed, will be able to verify the authenticity of the image on the verification website. The user can input the image data they received from someone who used our application, and their address. And we will know from the hash that this image is a real image from a real device with specific metadata.

## Technology
1. IOTA Identity
2. IOTA Notarization
3. IOTA Gas Station
4. IOTA Closed-Loop Token
5. IOTA Blockchain Move Package
6. Rust Uniffi (Android-Rust Interop)
7. Kotlin (Android Application Development)
8. Google Play Integrity API
9. Google Play Confidential VM

### Architecture Diagram

<img src="../Architecture Diagram.png"></img>

### Interesting Implementation Details

1. Even when there is no official Android SDK support for IOTA, we have implemented our Android application using Uniffi to allow communication between JVM and Rust. This enables us to use the Rust crates that IOTA Developers have created.
2. Google Play Integrity API only supports applications installed via the Play Store. So, the GitHub downloaded version will not work properly. We need to request that we add you to our internal testers list on the Play Store.

## Contributers
- <a href="https://github.com/DreamerChaserHAH">Victor Mak<a>
- <a href="https://github.com/chiwjieren">Chiw JieRen<a>
- <a href="https://github.com/JNHNG0205">Jun Heng</a>
- <a href="https://github.com/MrJuna1d">Junaid<a>
- <a href="https://github.com/Zeddli">Sam<a>
