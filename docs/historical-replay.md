# Historical dataset replay and anonymous export

Open **Admin → Shifts**, choose a service date, and open Plan comparison. Leave the local cutoff blank for the original full-day replay. Set **As of (local time)** to evaluate the same recorded arrival cohort and all candidate schedules using only arrivals known by that cutoff. The result identifies the resolved cutoff. Use the dated CSV link to export the matching anonymous cohort of entry times, entry counts, and availability timestamps.

Live crossings may include a bridge capture timestamp. Receipt time remains separate and limits historical visibility. Live legacy rows are available at their original recording timestamp. Simulated rows include the model clock at receipt and the virtual-circuit epoch. Historical runs use the most recent known epoch for that selected date. The current simulation day uses its active epoch. A simulated legacy row without receipt and epoch provenance is withheld from the as-of cohort. Captured or received times beyond the selected cutoff cannot enter a replay. The original full-day comparison retains compatibility with existing records.

Use a historical export to prepare a field check. CSV exports contain no user details, payment records, or device identifiers. Keep operational files on an approved device and use the synthetic browser and unit fixtures for a software demonstration.
