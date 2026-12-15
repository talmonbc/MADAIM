# Troubleshooting guide

| Symptom | Likely causes | What to try |
|---|---|---|
| Upload fails ("avrdude: stk500_getsync") | Wrong board/port; cable is charge-only; something on pins 0/1 | Tools → Board = Arduino Uno, pick correct port, try another USB cable, unplug pins 0/1 |
| LED never lights | LED reversed (long leg = +); no resistor loop closed; wrong pin | Flip LED, check GND, test with pin 13 built-in LED |
| Button reads randomly | Floating input | Use `INPUT_PULLUP` and wire button to GND |
| Motors don't move | No motor battery; no common GND; ENA not high/PWM; low battery | Measure battery voltage, join grounds, test driver with a jumper |
| Motors spin but Uno resets | Motors draw too much from shared supply | Separate motor battery, add 100 µF capacitor across motor supply |
| Car veers to one side | Motors differ in speed | Add per-side speed offset; calibrate with `analogWrite` values |
| Robot spins instead of going straight | One motor wired reversed | Swap that motor's two wires or invert in code |
| Ultrasonic always 0 / huge | TRIG/ECHO swapped; no 5 V; soft/angled surface | Check wiring, print raw `pulseIn`, test against a flat wall |
| Servo jitters or buzzes | Power sag; shared 5 V with motors | Power servo from separate supply, common GND |
| Serial Monitor shows garbage | Baud mismatch | Match `Serial.begin(9600)` to monitor setting |
| Sketch behaves oddly after a while | `delay()` blocking; `int` overflow; memory | Use `millis()`, `unsigned long`, check SRAM use |
| Line follower oscillates | Thresholds/speed too aggressive | Lower speed, calibrate sensors on black/white, add proportional control |

## Isolation checklist
1. Test the board alone (Blink).
2. Test each sensor/actuator alone.
3. Combine two at a time.
4. Print every sensor value to Serial before using it in logic.
