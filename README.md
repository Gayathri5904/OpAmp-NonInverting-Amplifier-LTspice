Design and simulate a non-inverting amplifier using an operational amplifier in LTspice.
Specifications:
Input Signal: SINE(0 50m 60)
R1 = 10kΩ
Rf = 10kΩ
Supply Voltage: ±5V

Expected Gain = 1 + (Rf/R1) = 2

Results:
Input amplitude: 50mV
Output amplitude: 100mV
Frequency: 60 Hz
Output verified using transient analysis (.tran 100m)

Tools Used:
LTspice
UniversalOpamp2 model



Concepts Demonstrated
Op-amp non-inverting configuration
Gain calculation = 2 
Dual power supply configuration
Transient analysis in LTspice
