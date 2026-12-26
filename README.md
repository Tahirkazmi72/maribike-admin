# MariaBike Admin

Admin website for MariaBike: live bikes, alarms, rides, reports, users and locks.

Only accounts with the admin role can sign in, and Firestore security rules decide
what each account may read or change.

The source lives in the private MariaBike repository, in `admin_web/`; this repository
only publishes the website with GitHub Pages.

## App video

A 2-minute explainer of how MariaBike works: the rider app (real Android screens, the
map and the lock IMEI blurred), then the whole system: Bluetooth, the lock's 4G data to the
lock server and Firebase, alarm pushes, commands back to the lock, and the admin website: [video/mariabike-app-explainer.mp4](video/mariabike-app-explainer.mp4)

Direct link: https://tahirkazmi72.github.io/maribike-admin/video/mariabike-app-explainer.mp4

High quality (1080p): https://tahirkazmi72.github.io/maribike-admin/video/mariabike-how-it-works-HQ.mp4
