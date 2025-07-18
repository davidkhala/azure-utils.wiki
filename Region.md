# Region
A region is a geographical area on the planet that contains 1+ nearby datacenters

# Region pairs
Most Azure regions are paired with another region within the same geography (such as US, Europe, or Asia) at least 300 miles away. 
- if a region in a pair was affected by a natural disaster, services would automatically fail over to the other region in its region pair.
- e.g. (West US, East US)
- Most regions are paired in bi-directions, except for:
  - West India’s secondary region is South India, but South India's secondary region is Central India
- Exceptional pairs paired with a region outside of its geography
  - (South-East Asia, East Asia), Brazil South's secondary region is South Central US