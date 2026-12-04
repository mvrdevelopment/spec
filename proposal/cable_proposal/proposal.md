# Cable definition GDTF

## Linked issues:

https://github.com/mvrdevelopment/spec/issues/296
https://github.com/mvrdevelopment/spec/issues/288

## Problem

Requirements: allow to exchange information about cables, connecting Connections in MVR.

## Proposal

Create a Cable Geometry in GDTF. Each connector is a `WiringObject`. Each
`Conductors` identifies its `SignalType` and contains `PinPatch` entries
that connect numbered pins on the cable's wiring objects.
Create a Cable object in MVR, link it to GDTF file.
Link cable to Connections objects.
See edited gdtf-spec.md and mvr-spec.md for modifications.

## Examples

### Power cable, Schuko to Schuko

```xml
<Cable Name="Power Cable Schuko to Schuko"
       CableType="Power cable"
       LengthMin="1.0"
       LengthMax="25.0"
       LengthArbitrary="False"
       AvailableLengths="1.0,5.0,10.0,25.0"
       Diameter="0.02"
       WeightPerMeter="0.002"
       InstallationRating="Touring">
  <WiringObject Name="A"
                ConnectorType="CEE 7/7"
                ComponentType="Input"
                SignalType="Power"
                PinCount="3" />
  <WiringObject Name="B"
                ConnectorType="CEE 7/7"
                ComponentType="Output"
                SignalType="Power"
                PinCount="3" />
  <Conductors Name="Power" SignalType="Power" CrossSection="1.5" WireCount="3" VoltageRating="250" CurrentRating="16">
    <PinPatch FromWiringObject="A" FromPin="1" ToWiringObject="B" ToPin="1" />
    <PinPatch FromWiringObject="A" FromPin="2" ToWiringObject="B" ToPin="2" />
    <PinPatch FromWiringObject="A" FromPin="3" ToWiringObject="B" ToPin="3" />
  </Conductors>
</Cable>
```

### Power cable, Schuko to PowerTrueOne

```xml
<Cable Name="Power Cable Schuko to PowerTrueOne"
       CableType="Power cable"
       LengthMin="1.0"
       LengthMax="25.0"
       LengthArbitrary="False"
       AvailableLengths="1.0,5.0,10.0,25.0"
       InstallationRating="Touring">
  <WiringObject Name="A"
                ConnectorType="CEE 7/7"
                ComponentType="Input"
                SignalType="Power"
                PinCount="3" />
  <WiringObject Name="B"
                ConnectorType="PowerTrueOne"
                ComponentType="Output"
                SignalType="Power"
                PinCount="3" />
  <Conductors Name="Power" SignalType="Power" CrossSection="1.5" WireCount="3" VoltageRating="250" CurrentRating="16">
    <PinPatch FromWiringObject="A" FromPin="1" ToWiringObject="B" ToPin="1" />
    <PinPatch FromWiringObject="A" FromPin="2" ToWiringObject="B" ToPin="2" />
    <PinPatch FromWiringObject="A" FromPin="3" ToWiringObject="B" ToPin="3" />
  </Conductors>
</Cable>
```

### DMX cable, XLR to XLR

```xml
<Cable Name="DMX Cable XLR to XLR"
       CableType="DMX cable"
       LengthMin="1.0"
       LengthMax="100.0"
       LengthArbitrary="False"
       AvailableLengths="1.0,5.0,10.0,25.0,50.0,100.0"
       InstallationRating="Touring">
  <WiringObject Name="A"
                ConnectorType="XLR3"
                ComponentType="Input"
                SignalType="DMX512"
                PinCount="3" />
  <WiringObject Name="B"
                ConnectorType="XLR3"
                ComponentType="Output"
                SignalType="DMX512"
                PinCount="3" />
  <Conductors Name="DMX" SignalType="DMX512" WireCount="3" Impedance="120">
    <PinPatch FromWiringObject="A" FromPin="1" ToWiringObject="B" ToPin="1" />
    <PinPatch FromWiringObject="A" FromPin="2" ToWiringObject="B" ToPin="2" />
    <PinPatch FromWiringObject="A" FromPin="3" ToWiringObject="B" ToPin="3" />
  </Conductors>
</Cable>
```

### Combined cable, power and DMX, four connectors

```xml
<Cable Name="Power and DMX Combo, split ends"
       CableType="Combined power and DMX cable"
       LengthMin="1.0"
       LengthMax="50.0"
       LengthArbitrary="False"
       AvailableLengths="1.0,5.0,10.0,25.0,50.0"
       InstallationRating="Touring">
  <WiringObject Name="Power-In"
                ConnectorType="CEE 7/7"
                ComponentType="Input"
                SignalType="Power"
                PinCount="3" />
  <WiringObject Name="Power-Out"
                ConnectorType="PowerTrueOne"
                ComponentType="Output"
                SignalType="Power"
                PinCount="3" />
  <WiringObject Name="DMX-In"
                ConnectorType="XLR3"
                ComponentType="Input"
                SignalType="DMX512"
                PinCount="3" />
  <WiringObject Name="DMX-Out"
                ConnectorType="XLR3"
                ComponentType="Output"
                SignalType="DMX512"
                PinCount="3" />
  <Conductors Name="Power" SignalType="Power" CrossSection="1.5" WireCount="3" VoltageRating="250" CurrentRating="16">
    <PinPatch FromWiringObject="Power-In" FromPin="1" ToWiringObject="Power-Out" ToPin="1" />
    <PinPatch FromWiringObject="Power-In" FromPin="2" ToWiringObject="Power-Out" ToPin="2" />
    <PinPatch FromWiringObject="Power-In" FromPin="3" ToWiringObject="Power-Out" ToPin="3" />
  </Conductors>

  <Conductors Name="DMX" SignalType="DMX512" WireCount="3" Impedance="120">
    <PinPatch FromWiringObject="DMX-In" FromPin="1" ToWiringObject="DMX-Out" ToPin="1" />
    <PinPatch FromWiringObject="DMX-In" FromPin="2" ToWiringObject="DMX-Out" ToPin="2" />
    <PinPatch FromWiringObject="DMX-In" FromPin="3" ToWiringObject="DMX-Out" ToPin="3" />
  </Conductors>
</Cable>
```

### Open issue — power and DMX on a single connector at each end

The cable below carries power on pins 1–3 and DMX512 on pins 4–6 of each
six-pin connector. The two bundles describe the cable pinout. On the fixture,
a `WiringObject` has only one `SignalType` for the entire connector. MVR can
reference that connector, but a reader cannot use its `SignalType` to verify
both sets of pins. How a fixture declares those signal assignments remains open.
One possible solution is to use a grouping geometry like on the example below:

```xml
<Cable Name="Power and DMX Combo, single connector each side"
       CableType="Combined power and DMX cable"
       LengthMin="1.0"
       LengthMax="50.0"
       LengthArbitrary="False"
       AvailableLengths="1.0,5.0,10.0,25.0,50.0"
       InstallationRating="Touring">
        <Geometry Name="Amphenol IN" >
          <WiringObject ComponentType="Input" ConnectorType="Amphenol"  Name="Amp Pwr IN" Orientation="Left" PinCount="3" SignalLayer="1" SignalType="Power" />
          <WiringObject ComponentType="NetworkInput" ConnectorType="Amphenol"  Name="Amp DMX IN" Orientation="Left" PinCount="3"  SignalLayer="2" SignalType="DMX512" />
        </Geometry>
        <Geometry Name="Amphenol OUT" >
          <WiringObject ComponentType="Output" ConnectorType="Amphenol" Name="Amp Pwr OUT" Orientation="Left" PinCount="3" SignalLayer="1" SignalType="Power"/>
          <WiringObject ComponentType="NetworkOutput" ConnectorType="Amphenol" Name="Amp DMX OUT 1" Orientation="Left" PinCount="3" SignalLayer="2" SignalType="DMX512" />
        </Geometry>
  <Conductors Name="Power" SignalType="Power" CrossSection="1.5" WireCount="3" VoltageRating="250" CurrentRating="16">
    <PinPatch FromWiringObject="Amphenol IN.Amp Pwr IN" FromPin="1" ToWiringObject="Amphenol OUT.Amp Pwr OUT" ToPin="1" />
    <PinPatch FromWiringObject="Amphenol IN.Amp Pwr IN" FromPin="2" ToWiringObject="Amphenol OUT.Amp Pwr OUT" ToPin="2" />
    <PinPatch FromWiringObject="Amphenol IN.Amp Pwr IN" FromPin="3" ToWiringObject="Amphenol OUT.Amp Pwr OUT" ToPin="3" />
  </Conductors>

  <Conductors Name="DMX" SignalType="DMX512" WireCount="3" Impedance="120">
    <PinPatch FromWiringObject="Amphenol IN.Amp DMX IN" FromPin="1" ToWiringObject="Amphenol OUT.Amp DMX OUT 1" ToPin="1" />
    <PinPatch FromWiringObject="Amphenol IN.Amp DMX IN" FromPin="2" ToWiringObject="Amphenol OUT.Amp DMX OUT 1" ToPin="2" />
    <PinPatch FromWiringObject="Amphenol IN.Amp DMX IN" FromPin="3" ToWiringObject="Amphenol OUT.Amp DMX OUT 1" ToPin="3" />
  </Conductors>
</Cable>
```

## Cable definition MVR

```xml
  <Cable
    uuid="7C6B12E5-0AC9-45B2-99EA-5C7C9D9F5A10"
    name="Power and DMX Combo, split ends, 25 m"
    length="25.0">
    <GDTFSpec>MyCables.gdtf</GDTFSpec>
    <GDTFMode>Power and DMX Combo, split ends</GDTFMode>
</Cable>
```
For the split-end cable, the power and DMX connections reference separate fixture connectors and share the same cable UUID.

```xml
<Connection
  own="PowerOut"
  other="PowerIn"
  toObject="..."
  cable="7C6B12E5-0AC9-45B2-99EA-5C7C9D9F5A10"/>
<Connection
  own="DMXOut"
  other="DMXIn"
  toObject="..."
  cable="7C6B12E5-0AC9-45B2-99EA-5C7C9D9F5A10"/>
```
