## Settings
description of each setting located in the `sram.c`. The settings van be updated using the debug interface
 
| Setting                | Default  | unit  | Description                                                          | version |
| --------------------   | -------- | -------|-------------------------------------------------------------------- |---------|
| Go_Home_Direction      | 0        | 0 = left 1 = right | Direction of perimeter track he mower goes (right TBD)  | 1.0.0   |
| Battery_Low_Limit      | 22.00.   | Volt    | Battery low limit when go home is triggered                        | 1.0.0   | 
| Battery_High_Limit     | 25.200   | Volt    | Battery high limit, charge allowed to be disconnected              | 1.0.0   |
| Boundary_Timeout       | 6        | Sec     | Timeout till the mower shots down if outside boarder               | 1.0.0   |
| Cutter_Limit           | 2.5      | Multiply| Max limit for cutter motor (multiplied vid inital value)           | 1.0.0   |






settings.Config_Set = 42;
	settings.Go_Home_Direction = 0;
	settings.Battery_Low_Limit = 25.20;
	settings.Battery_High_Limit = 29.00;
	settings.Boundary_Timeout = 6;
	settings.Cutter_Limit = 2.5;
	settings.HoldChargeDetection = 350;
	settings.MotorSpeedUpdateFreq = 100;
	settings.Outside_Threshold = 8;
	settings.Motor_Limit = 4.0;
	settings.Overturn_Limit = 35;
	settings.Signal_Integrity_IN = 0.60;
	settings.Signal_Integrity_OUT = -0.80;
	settings.WorkingHourStart = 10;
	settings.WorkingHourEnd = 22;
	settings.kp = 0.05;
	settings.ki = 0.0;
	settings.kd = 0.04;
	settings.Motor_Max_Limit = 2.2;
	settings.Motor_Min_Limit = 0.5;
	settings.magValue = 370;
	settings.magMinValue = 350;
	settings.voltageMultiply = 6.375;
	settings.proximitySpeed = 0.80;
	settings.movement = 0.62;
	settings.motorMaxSpeed = 2800;
	settings.motorMinSpeed = 2000;
	settings.cutterSpeed = 3000;
	settings.adcLevel = 1267;
	settings.move_count_limit = 5;
	settings.bumber_count_limit = 10;
	settings.BatteryChargeTime = 60;
	settings.perimeterTrackerSpeed = 2400;