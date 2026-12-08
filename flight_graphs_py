import numpy as np
import matplotlib.pyplot as plt


def plot_flight(history, goal_number, maneuver):
    """Plot one maneuver from rows of [time, x, y, z, w1..w4, tau1..tau4]."""
    data = np.asarray(history, dtype=float)

    time = data[:, 0]             # seconds
    position = data[:, 1:4]       # x, y, z in meters
    rotor_speed = data[:, 4:8]    # four rotor speeds in rad/s
    motor_torque = data[:, 8:12]  # four motor torques in N m

    # 1. Center-of-mass position versus time
    fig, ax = plt.subplots(figsize=(7, 3.5))

    for values, label, style in zip(position.T, ["x", "y", "z"], ["-", "--", ":"]):
        ax.plot(time, values, linestyle=style, label=label)

    ax.set_title(f"{maneuver}: center-of-mass position")
    ax.set_xlabel("Time (s)")
    ax.set_ylabel("Position (m)")
    ax.legend()
    ax.grid(alpha=0.3)
    fig.tight_layout()
    fig.savefig(f"{goal_number}_COM.png", dpi=200)
    plt.show()

    # 2. One speed graph per rotor, with the same scale for all four
    fig, axes = plt.subplots(2, 2, figsize=(7, 5), sharex=True, sharey=True)

    for rotor, ax in enumerate(axes.flat):
        ax.plot(time, rotor_speed[:, rotor])
        ax.set_title(f"Rotor {rotor + 1}")
        ax.ticklabel_format(axis="y", useOffset=False)
        ax.grid(alpha=0.3)

    fig.suptitle(f"{maneuver}: rotor speeds")
    fig.supxlabel("Time (s)")
    fig.supylabel("Rotor speed (rad/s)")
    fig.tight_layout()
    fig.savefig(f"{goal_number}_RotorSpeeds.png", dpi=200)
    plt.show()

    # 3. Battery power from the report's 70% motor and ESC efficiency
    efficiency = 0.70
    shaft_power = np.sum(motor_torque * rotor_speed, axis=1)
    battery_power = shaft_power / efficiency

    fig, ax = plt.subplots(figsize=(7, 3.5))
    ax.plot(time, battery_power)
    ax.set_title(f"{maneuver}: battery power")
    ax.set_xlabel("Time (s)")
    ax.set_ylabel("Power (W)")
    ax.ticklabel_format(axis="y", useOffset=False)
    ax.grid(alpha=0.3)
    fig.tight_layout()
    fig.savefig(f"{goal_number}_Power.png", dpi=200)
    plt.show()

    # 4. Energy used versus available battery energy
    # Average power in each interval times its duration gives joules.
    interval_power = (battery_power[:-1] + battery_power[1:]) / 2
    energy_used_wh = np.sum(interval_power * np.diff(time)) / 3600

    # The report uses 80% of 1.4 Ah and a linear voltage drop from 25.2 to 19.8 V.
    usable_charge_ah = 0.80 * 1.4
    average_voltage = (25.2 + 19.8) / 2
    available_energy_wh = usable_charge_ah * average_voltage

    print(f"{maneuver}: {energy_used_wh:.3f} Wh used")
    print(f"Available battery energy: {available_energy_wh:.2f} Wh")
    print(f"Percentage used: {100 * energy_used_wh / available_energy_wh:.1f}%")
