
> **Business contact still listed.** Checked 2027-01-01: the CXR-M card on `developerdoc.rokid.com/sdk` links to a publicly readable CXR-M v1.1.0 introduction, which this page follows. That introduction still lists **Glasses.BD@rokid.com** as the business contact. A publicly readable page does not by itself mean that access to the SDK or technical support is open. Other content in this directory draws on the publicly documented v1.0.1 release and on reverse-engineered findings from Maven artifacts; it is not an officially distributed document.

The CXR-M SDK is a mobile developer toolkit, used mainly to build phone apps that control and work together with Rokid Glasses. _**It serves the same role as the Rokid AI app and cannot be used at the same time as the Rokid AI app on the same device.**_

With the CXR-M SDK, developers can establish a stable connection to the glasses for data communication, real-time audio/video retrieval, and scene customization. It is suited to apps that need phone-side UI interaction, remote control, or complex features delivered in cooperation with the glasses. The CXR-M SDK is currently available for Android only.

Developers can also build a glasses-side app that integrates the CXR-S SDK and communicates with CXR-M on the mobile side. This allows more flexible collaboration between glasses and phone, and more complex applications.

See [release-notes.md](release-notes.md) for the full version history. The latest **officially documented** release is **v1.1.0** (2026-04-01). Maven's current release is **v1.2.2** (uploaded 2026-06-09), and Rokid has not published a changelog for anything after v1.1.0 (checked 2027-01-01).

## Business Contact

**[Glasses.BD@rokid.com](mailto:Glasses.BD@rokid.com)**

## CXR SDK and Glasses Architecture

![CXR SDK and Glasses architecture](https://rokid-ota.oss-cn-hangzhou.aliyuncs.com/toB/Document/CXR/1.0.9/SDK%20%E6%96%B0%E6%9E%B6%E6%9E%84.png)

## Rokid Glasses Device Connection and Management

Developers can use the CXR-M SDK to connect to Rokid Glasses, and to reconnect after a connection has been successfully established.

- Initialize the connection
- Reconnect

## Rokid Glasses Audio Control

Developers can use the CXR-M SDK to obtain audio from Rokid Glasses and to control the glasses' pickup mode.

- Subscribe to Rokid Glasses audio
- Control the Rokid Glasses pickup mode

## Rokid Glasses Photo Control

Developers can use the CXR-M SDK to make Rokid Glasses take photos and to obtain the results directly.

- Set photo parameters and take a photo
- Take a photo and get the resulting image

## Rokid Glasses Video Recording Control

Developers can use the CXR-M SDK to make Rokid Glasses record video and to obtain the results directly.

- Set video recording parameters and control recording on Rokid Glasses
- Get the video stream

## Rokid Glasses Media File Sync

Developers can use the CXR-M SDK to get the number of media files on Rokid Glasses and sync those files to the mobile device.

- Get the number of unsynced files on Rokid Glasses
- Sync media files
- Connect to the Wi-Fi P2P Group on Rokid Glasses

## Rokid Glasses Custom UI

Developers can use the CXR-M SDK to create custom UIs and display them on Rokid Glasses.

- Supports `RelativeLayout` and `LinearLayout`
- Supports `ImageView` and `TextView`
- Supports Lottie animations
- Supports updating the UI

## TTS and Notifications/Toasts on Rokid Glasses

Developers can use the CXR-M SDK to use TTS on Rokid Glasses, and to display notifications and Toasts on the glasses.

- Send TTS content to Rokid Glasses and play it back with TTS
- Display Toast content on Rokid Glasses
- Display notification content on Rokid Glasses

## Rokid Glasses Custom Commands

Developers can use the CXR-M SDK to exchange custom commands efficiently with glasses-side apps built on the CXR-S SDK, and so create their own glasses and mobile use cases.

- Send custom commands
- Receive custom commands from glasses-side apps

## Rokid Glasses Custom Scene Interaction

Developers can use the CXR-M SDK to quickly integrate the scene interaction flows defined by YodaOS-Sprite and develop custom features based on those scenes.

- Custom AI assistant
- Custom translation
- Custom teleprompter
- Custom display

## Rokid Glasses Assist Service (from v1.0.1)

> **Carried over from the v1.0.1 page.** The v1.1.0 introduction no longer has this section. It is kept for reference and may not describe current behavior.

The v1.0.1 page stated that developers can use the CXR-M SDK to access the services within Rokid Assist Service, including:

- Audio recording
- Photo capture
- Video recording
- File transfer (Feichuan / 飞传)

> **Note (v1.0.1):** Rokid Assist Service is a series of services provided by Rokid based on YodaOS-Sprite. If any of these services are disabled they cannot be used through the CXR-M SDK.

> Source: `https://custom.rokid.com/prod/rokid_web/57e35cd3ae294d16b1b8fc8dcbb1b7c7/pc/cn/0ae2153f5e32433e9f7ce43a6b5c922a.html` (v1.1.0, scraped 2027-01-01). The Rokid Glasses Assist Service section is from `https://custom.rokid.com/prod/rokid_web/57e35cd3ae294d16b1b8fc8dcbb1b7c7/pc/cn/9d9dea4799ca4dd2a1176fedb075b6f2.html` (v1.0.1, scraped 2026-06-11).
