# YumeProof
> Prove that the image you took is a real image using your mobile device

<center><img src="https://avatars.githubusercontent.com/u/221645550?s=200&v=4"></img></center>

It is impossible to count the amount of images/pictures that we see every day whether it is through messaging applications or social media applications. With the existence of AI, Deepfakes and even skilled image-editors, it has become harder and harder for general public to determine whether if an image is real or not, which cause a wide range of issues.

## Example Scenario
With the rise of AI, even "vibe-editors" can edit and polish images in high quality easily using natural languages. On one hand, it allows more creative-freedom and allows people (who otherwise cannot) to unleash their imagination with the assistance of AI. On another hand, AI-related deepfakes have almost become common place that it has become the norm in our every day social media. Imagine a case where the scammer stole an invoice of a receipt, edit it, and send it to someone else to bill who unknowingly bill them because they did not realize, it was in fact, an edited image?

## Solution

**YumeProof** is a Hackathon Proof-of-Concept Android Mobile Application for <a href="https://lu.ma/6d0xwfqw">IOTA Blockchain Hackathon</a> that aims to tackle this particular problem by:
### Proof-Of-Real-Device

Using <a href="https://cloud.google.com/confidential-computing/confidential-vm/docs/confidential-vm-overview">Google Confidential VM</a>'s Trusted Executive Environment, a verifiable backend system integrating with <a href="https://developer.android.com/google/play/integrity">Google Play Integrity API</a> is set up. Once a new device is setup, it generates a DID on IOTA Blockchain using <a href="https://docs.iota.org/developer/iota-identity/">IOTA Identity</a> framework to uniquely identify itself. The device will authenticate itself by interacting with the Google's API and our backend system. Once our backend system has received approval from <a href="https://developer.android.com/google/play/integrity">Google Play Integrity API</a>, the DID associated with our unique backend system running in TEE will issue Verifiable Credentials that verifies that the device is a real device running our application using IOTA Identity.

### Proof-Of-Real-Image

With the device authenticated using verifiable credentials, the user can now take picture within our application which will be hashed (including their meta-data) using their device specific private key tied to their DID which is not extractable due it being stored within Android Keystore. Here <a href="https://docs.iota.org/developer/iota-notarization/"> IOTA Notarization</a> is used to notarize the existence of the image permanently on chain using Locked Notarization method. Since the device-related DID is authenticated, we can safely conclude that the any image that is signed with the private key related to this particular DID is real as well.

To allow the project to be able to sustain and developed long term, the project will also incorporate monetization mechanisms. The users can purchase "Notarization Credits" in the form of <a href="https://docs.iota.org/developer/standards/closed-loop-token">IOTA Closed Loop Tokens</a>. We will allow the users that spend the credits to have their Notarization data object indexed by our Main Smart Contract, which would allow them to easily verify the authencity of an image.

To ensure better UX, <a href="https://www.iota.org/products/gas-station">IOTA Gas Station</a> is used to sponsor gas fees for the users so as to abstract away the blockchain interaction UX, and make them use the application without having to be familiar with Blockchain at all, while benefitting from the benefits Blockchain provides.

### Verification

Anyone, whether if they have the mobile application installed or not installed, will be able to verify the image authenticity on the verification website. The user can input the image data they receieved from someone that used our application, and their address. And we will know from the hash that, this image is a real image from a real device with specific metadata.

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

1. Even when there is no official Android SDK support for IOTA, we have implemented our Android application using Uniffi to allow communication between JVM and Rust. This allows us to use the Rust crates, IOTA Developers have created.
2. Google Play Integrity API only supports applications installed via play store. So github downloaded version will not work properly. It is necessary to request us to add you to our internal testers list on Play Store.

## Contributers
- <a href="https://github.com/DreamerChaserHAH">Victor Mak<a>
- <a href="https://github.com/chiwjieren">Chiw JieRen<a>
- <a href="https://github.com/JNHNG0205">Jun Heng</a>
- <a href="https://github.com/MrJuna1d">Junaid<a>
- <a href="https://github.com/Zeddli">Sam<a>