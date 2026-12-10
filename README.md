# Bulding-Energy-Records
# Building Energy Records
# Student Name: ALIWAHAB
# Registration No.: 24jzele0589
## lab 4
import math


class BuildingEnergyRecord:
    """Store and calculate energy data for one building."""

    def __init__(
        self,
        building_id: str,
        load_kw: float,
        pv_kw: float,
        battery_power_kw: float,
    ) -> None:
        """Initialize one record after validating its identifier and readings."""
        if not isinstance(building_id, str) or not building_id.strip():
            raise ValueError("building_id must be a non-empty string.")

        readings = {
            "load_kw": load_kw,
            "pv_kw": pv_kw,
            "battery_power_kw": battery_power_kw,
        }
        for name, value in readings.items():
            if not isinstance(value, (int, float)) or not math.isfinite(value):
                raise ValueError(f"{name} must be a finite number.")

        if load_kw < 0:
            raise ValueError("load_kw must be non-negative.")
        if pv_kw < 0:
            raise ValueError("pv_kw must be non-negative.")

        self.building_id = building_id.strip()
        self.load_kw = float(load_kw)
        self.pv_kw = float(pv_kw)
        # Positive battery power means discharge; negative means charging.
        self.battery_power_kw = float(battery_power_kw)

    def net_grid_power(self) -> float:
        """Return grid power in kW; positive is import and negative is export."""
        return self.load_kw - self.pv_kw - self.battery_power_kw

    def renewable_fraction(self) -> float:
        """Return the direct-PV share of load as a fraction from 0.0 to 1.0.

        Battery energy is excluded because this record does not track its source.
        """
        if self.load_kw == 0:
            return 0.0
        return min(self.pv_kw, self.load_kw) / self.load_kw

    def describe(self) -> str:
        """Return a readable summary of this building's operating record."""
        net_kw = self.net_grid_power()
        if net_kw > 0:
            grid_status = "grid import"
        elif net_kw < 0:
            grid_status = "grid export"
        else:
            grid_status = "balanced with grid"
        return (
            f"{self.building_id}: load={self.load_kw:.2f} kW, "
            f"PV={self.pv_kw:.2f} kW, "
            f"battery={self.battery_power_kw:+.2f} kW, "
            f"net grid={net_kw:.2f} kW ({grid_status}), "
            f"direct-PV renewable fraction={self.renewable_fraction():.1%}"
        )
