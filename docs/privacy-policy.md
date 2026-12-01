# Privacy Policy

**Why Not! Image Carousel!** (Android library)

**Effective date:** 1 December 2026

This Privacy Policy explains how the open-source Android library **Why Not! Image Carousel!**
(the "Library") handles data. The Library is developed by **Md. Mahmudul Hasan Shohag**
("ImaginativeShohag", "we", "us") and distributed as:

```
org.imaginativeworld.whynotimagecarousel:whynotimagecarousel
```

The Library is a user interface component that other developers include in their own apps (the
"Host App"). This policy covers the Library only. The Host App's own privacy policy governs how
that app handles user data.

## Summary

- We do not receive, collect, store, sell or share any personal or sensitive user data through the Library.
- The Library has no servers, user accounts, advertising, analytics, tracking or crash-reporting code.
- The Library connects to the internet only to load images from URLs that the Host App provides.
- Loaded images may be cached on the user's device.

## Data we collect

None. The Library does not send any data to us. On its own, it does not access the user's name, email address,
contacts, precise location, camera, microphone, messages, files, advertising ID or other device
identifiers.

Taps, swipes and scrolling are processed in memory to operate the carousel. They may be passed to
callbacks that the Host App has registered. The Library does not record or transmit them.

## Data handled on behalf of the Host App

The Host App may give the Library image URLs, image resources, captions and optional HTTP headers.
The Library uses them only to display the carousel. It does not send captions over the network.

### Loading images from the internet

When the Host App provides a remote image URL, the Library loads it directly from that address using
the [Glide](https://github.com/bumptech/glide) image loading library. As with any internet request,
the image server may receive:

- the device's IP address, from which an approximate location may be inferred;
- the requested URL and the time of the request;
- standard request information such as the user agent, which may include the device model and
  Android version; and
- any HTTP headers that the Host App provides.

The Host App chooses the image server. These requests do not pass through our servers, and we cannot
see them. The privacy policies of the Host App and of the server operator apply to them.

If the Host App uses only images bundled with the app, the Library makes no network requests.

### Storage on the device

Glide may keep images in memory and, by default, in the Host App's private cache directory, so that
they do not have to be downloaded again. The Host App can change this behaviour through its Glide
configuration.

The Library and Glide may also write technical messages to the local Android system log. These
messages can include image URLs. The Library does not transmit them.

## Permissions

| Permission | Purpose |
| --- | --- |
| `android.permission.INTERNET` | To load images from URLs provided by the Host App. |

The Library does not request any runtime (dangerous) permissions.

## Third-party components

- [Glide](https://github.com/bumptech/glide) loads and caches images, as described above.
- [CircleIndicator](https://github.com/ongakuer/CircleIndicator) draws the page indicator.
- Kotlin, AndroidX and Material Components for Android provide standard platform and interface
  features.

We do not use these components to collect user data.

## Information from Google Play

As the provider of the Library, we may have access to usage statistics and crash reports that Google
makes available through the [Google Play SDK Console](https://play.google.com/sdk-console). Google
collects this information, not the Library, and
[Google's Privacy Policy](https://policies.google.com/privacy) applies. We use it only to
understand adoption of the Library, fix problems and tell developers about critical issues.

## Data sharing and sale

We do not sell user data. We have no user data from the Library to share with anyone.

## Data retention and deletion

We hold no user data collected by the Library, so there is none for us to retain or delete. Cached
images stay on the device until Glide removes them, the Host App clears its cache, or the user clears
the app's cache or storage or uninstalls the app.

For data held by a Host App or an image server, please contact its operator.

## Security

The Library does not add its own encryption to network requests. Data in transit is encrypted when
the Host App provides HTTPS image URLs, and we recommend that developers use HTTPS only. Cached
images are stored by default in the Host App's private storage, which is protected by the Android app
sandbox.

## Children's privacy

The Library is not directed at children and does not knowingly collect data from anyone, including
children. Developers of apps for children are responsible for ensuring that their image servers and
content meet the applicable requirements.

## Guidance for developers

You are responsible for your app's privacy policy and Google Play Data safety declaration. When
using the Library:

- The Library itself sends no data to its developer, so it requires no declaration for that purpose.
- Consider the image servers you use, including any server logs of IP addresses or other request
  information, and declare that data where required.
- Do not place personal or sensitive data in image URLs. Send credentials in HTTP headers only to
  servers you trust, over HTTPS.
- Any data you collect through the Library's callbacks is collected by your app.

## Changes to this policy

We may update this policy when the Library or applicable requirements change. We will publish the
updated version on this page with a new effective date. Earlier versions are available in the
[repository history](https://github.com/ImaginativeShohag/Why-Not-Image-Carousel/commits/master/docs/privacy-policy.md).

## Contact

For privacy questions, open an issue on
[GitHub](https://github.com/ImaginativeShohag/Why-Not-Image-Carousel/issues). Issues are public, so
please do not include personal or sensitive information.
