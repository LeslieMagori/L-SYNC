# L-SYNC
Direct-action cache-invalidation for distributed retail nodes, distibuted POS systems.

# Logic
Uses Murmur3-hashed Bloom Filter to broadcast state changes.
Terminals check the filter, if 'true', they fetch the delta.
