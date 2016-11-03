Here will be explained how and with which libraries Kaidan should be developed. If you have any suggestions, please open an issue.

## Back-End
The technical part should be made in C++ with the XMPP library Swiften (3.0, later 4.0) (Swift is the client, Swiften is the library). It is well maintained, because they have hired someone. So I see here the best chances for the future.

#### Links
https://github.com/swift/swift
http://swift.im/swiften.html

## GUI
The GUI should be written in Qt Quick (QML), Qt Quick Controls (soon Qt Quick Controls 2) and Kirigami.
Kirigami should be used for the most of elements, but simple things like buttons should be made with Qt Quick Controls.

#### Links
http://wiki.qt.io/Category:Developing_with_Qt::Qt_Quick
http://doc.qt.io/qt-5/qtquickcontrols-index.html
https://techbase.kde.org/Kirigami

## (probably) Supported Platforms
- Linux Desktop (x11 and wayland)
- Sailfish OS (Jolla)
- Plasma Mobile
- Android
- iOS (when Qt supports it)
- OS X
- Windows