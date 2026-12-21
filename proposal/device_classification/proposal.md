Add device classification to allow filtering and discovery.

Issues:

https://github.com/mvrdevelopment/spec/issues/35
https://github.com/mvrdevelopment/spec/issues/93
https://github.com/mvrdevelopment/spec/issues/354

Possible prior art implementations:

ANSI E1.20 - 2010 - Table A-5: Product Category Defines

Proposal:

Add Classification as a child of DeviceType:

| Child Node                                     | Mandatory | Description                              |
|------------------------------------------------|-----------|------------------------------------------|
| [Classification](#user-content-classification) | No        | The Classification node defines the primary and optional secondary classifications of the device. Classifications identify the general nature and functional roles of the device and may be used by applications for categorization, filtering and device selection. |

Classification has Primary and Secondary type, each with list of subtypes. The
list of types and subtypes is fixed and only extended by changes to the GDTF
Spec.

Classification types should have no spaces, either by using camel case
LightingFixture or an underscore Lighting_Fixture. Classification and
subclassification names shall be treated as case-insensitive.

Example to describe a moving head with a network gateway (node):

<Classification>
    <Primary Type="Fixture">
        <Subtype Value="MovingYoke"/>
        <Subtype Value="Profile"/>
    </Primary>
    <Secondary Type="Data">
        <Subtype Value="Gateway"/>
        <Subtype Value="Switch"/>
        <Subtype Value="Conversion"/>
    </Secondary>
</Classification>

Truss with an LED tape:

<Classification>
    <Primary Type="Structure">
        <Subtype Value="Truss"/>
    </Primary>
    <Secondary Type="Fixture">
        <Subtype Value="LEDTape"/>
    </Secondary>
</Classification>

Lighting console with an integrated gateway and network switch:

<Classification>
    <Primary Type="Control">
        <Subtype Value="LightingConsole"/>
    </Primary>
    <Secondary Type="Data">
        <Subtype Value="Gateway"/>
        <Subtype Value="Switch"/>
    </Secondary>
</Classification>

Network gateway:

<Classification>
    <Primary Type="Data">
        <Subtype Value="Gateway"/>
    </Primary>
</Classification>

Speaker:

<Classification>
    <Primary Type="Audio">
        <Subtype Value="Speaker"/>
    </Primary>
</Classification>

Proposed list of Classification types and subtypes:

Fixture (Lighting?)
    Static
    MovingYoke
    MovingMirror
    Wash
    Beam
    Profile
    Hybrid
    FollowSpot
    LEDTape
    LEDBar
    Conventional
    Laser
    Strobe
    Blinder
    Flood
    Pixel
    Effect

Cable
    Power
    Data
    Combined

Accessory
    Color
    Yoke
    Mirror
    Effect
    Beam
    Cover
    SafetyCable
    Filter
    Lens
    Barndoor
    TopHat

Structure
    Truss
    Clamp
    Adapter
    Hoist
    Base
    Stand
    Tower
    Platform
    RiggingHardware

Projector
    Static
    Moving
    Mirror

Atmospheric
    Effect
    Pyro
    Fog
    Haze
    Snow
    Bubble
    Wind
    Flame
    Confetti

Dimmer
    ACIncandescent
    ACFluorescent
    ACColdCathode
    ACNonDim
    ACELV
    ACOther
    DCLevel
    DCPWM
    CSLED

Power
    Control
    Source
    Distribution
    Battery
    UPS

Scenic
    Drive
    Drape
    Curtain
    Turntable
    Lift
    Screen
    Floor
    Chair
    Table
    Wall
    Ceiling

Data
    Distribution
    Conversion
    Switch
    Gateway
    Splitter
    Merger
    Router
    Wireless
    Repeater

Audio
    Amplifier
    Speaker
    Microphone
    Mixer
    Processor
    Subwoofer

Video
    MediaServer
    Visualizer
    Display
    LEDWall
    Camera
    Processor
    Switcher

Monitor
    ACLinePower
    DCPower
    Environmental
    Sensor
    Network

Control
    Controller
    BackupDevice
    LightingConsole
    RemoteControl
    Interface
    Tracking

Test
    ProtocolAnalyzer
    CableTester

Other
