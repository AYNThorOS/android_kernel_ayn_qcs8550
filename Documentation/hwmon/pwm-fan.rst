Kernel driver pwm-fan
=====================

This driver enables the use of a PWM module to drive a fan. It uses the
generic PWM interface thus it is hardware independent. It can be used on
many SoCs, as long as the SoC supplies a PWM line driver that exposes
the generic PWM API.

Author: Kamil Debski <k.debski@samsung.com>

Description
-----------

The driver implements a simple interface for driving a fan connected to
a PWM output. It uses the generic PWM interface, thus it can be used with
a range of SoCs. The driver exposes the fan to the user space through
the hwmon's sysfs interface.

The fan rotation speed returned via the optional 'fan1_input' is extrapolated
from the sampled interrupts from the tachometer signal within 1 second.

When the device tree gives 'cooling-levels', each level's duty cycle is
exposed as 'pwm1_auto_point<N>_pwm' (N = cooling state + 1, values 0-255) and
can be changed at run time. A new value takes effect at once if the fan is in
that state. The temperatures that select a state are the trip points of the
thermal zones the fan is bound to, which are writable through the thermal
sysfs interface when CONFIG_THERMAL_WRITABLE_TRIPS is enabled. Keep the values
non-decreasing: 'pwm1' writes are mapped back to a cooling state assuming so.
