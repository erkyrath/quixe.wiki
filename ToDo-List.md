Move iff code to gi_load, as a utility

Add an interface for displaying all save files, and deleting them

Add an interface for pulling out and displaying text files (see [[transcript hack]] in the meantime)

Accept "return" keystroke for load-select box (already works in Chrome)

iPhone-ization

Graphics (blorbed and not-blorbed)

setTimeout to drop control every N opcodes (IE only) (check pre-startup, timer, and input cases)

Trim buffer window history after user input, not after game update (so that very long turns don't vanish over the horizon)

## Already done

Acceleration opcodes (major speed improvement)

An offstack-like optimization for tracking local variables (about 3% improvement, fine)

Tighten up proto_map.js by using singleton objects for ArgInt(false), etc.
