## UB-ANC Agent API Information

This wiki page should help you get started writing your own missions using the [UB-ANC Agent](https://github.com/jmodares/UB-ANC-Agent/) software template code. It provides links to several resources that the UB-ANC Agent code leverages, as well as simple examples of how to do various basic tasks, such as arm a drone, takeoff, go to a GPS location, land, etc.

The UB-ANC Agent uses the Vehicle class from QGroundControl to control any MAVLink enabled drone. The UB-ANC Agent is designed to operate drones in Guided mode and relies heavily on Qt's QGeoCoordinate class for defining and manipulating geographical positions on the surface of the earth. Below, we provide links to resources on each of these components.

[Vehicle](https://github.com/mavlink/qgroundcontrol/blob/Stable_V3.2/src/Vehicle/Vehicle.h)

[MAVLink Common Message Set](https://mavlink.io/en/messages/common.html)

[Copter commands in Guided Mode](http://ardupilot.org/dev/docs/copter-commands-in-guided-mode.html)

[QGeoCoordinate](http://doc.qt.io/archives/qt-5.7/qgeocoordinate.html#QGeoCoordinate)


## Basic Operations

Here, we provide several examples of how to control the drone and read basic status information from it.

* ###### Get the current position of the drone (QGeoCoordinate):
```C++
        QGeoCoordinate gps_pos;
        gps_pos = m_mav->coordinate();
```

* ###### Altitude:
```C++
        double alt;
        alt = m_mav->altitudeRelative()->rawValue().toDouble();
```

* ###### Latitude:
```C++
        double lat;
        lat = m_mav->coordinate().latitude();
```

* ###### Longitude:
```C++
        double lon;
        lon = m_mav->coordinate().longitude();
```

* ###### Check if in guided mode:
```C++
        bool inGuidedMode;
        inGuidedMode = m_mav->guidedMode();
```

* ###### Takeoff to TAKEOFF_ALT:
```C++
        m_mav->sendMavCommand(m_mav->defaultComponentId(),
                        true,
                        true, // show error
                        0.0f, 0.0f, 0.0f, 0.0f, 0.0f, 0.0f,
                        TAKEOFF_ALT);
```

* ###### Takeoff to 2.5 meters:
```C++
        m_mav->guidedModeTakeoff();
```

* ###### Get vehicle ID:
```C++
        int id;
        id = m_mav->id();
```

* ###### Check if vehicle is armed:
```C++
        bool armed;
        armed = m_mav->armed();
```

* ###### Arm the vehicle:
```C++
        m_mav->setArmed(true);
```

* ###### Define new GPS coordinate based on current coordinate and desired distance and azimuth:
```C++
        QGeoCoordinate new_gps;
        new_gps = m_mav->coordinate().atDistanceAndAzimuth(10, 90);
        // Note: Azimuth 0 is North, 90 is East
```

* ###### Go to location (overwriting current target):
```C++
        QGeoCoordinate dest;
        m_mav->guidedModeGotoLocation(dest);
```

* ###### Figure out distance and azimuth to another coordinate from current coordinate:
```C++
        QGeoCoordinate dest; // need to assign some dest
        qreal dist;
        qreal azimuth;
        dist = m_mav->coordinate().distanceTo(dest);
        azimuth = m_mav->coordinate().azimuthTo(dest);
```

* ###### Set to land mode:
```C++
        m_mav->guidedModeLand();
```
* ###### Send data over the network:
```C++
        quint8 desID; // need to assign a destination ID
                      // broadcast if desID = BROADCAST_ID
        QByteArray data; // need to assign some data
        m_net->sendData(desID, data);
```