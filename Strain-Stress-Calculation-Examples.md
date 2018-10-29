# Example 1: Unconstrained Strain/Stress

# Example 2: Plane stress
* e11: 16-1_LD.cor_Log.gaussian.hdf5
* e22: 16-1_ND.cor_Log.gaussian.hdf5

**Use case 1**

1. Create a new session of plane stress
2. Load data
3. Check aligned grids
4. Calculate

**Use case 2**

1. Create a new session of unconstrained strain/stress
2. Load data
3. Reset the type to plane stress by changing the strain/stress type in combo-box
4. Check aligned grids
5. Calculate

# Switch between different type of strain/stress

**New use case 1**
    1. Load data to E11/E22/E33
    2. Check alignment and realize it shall be plane stress
    3. Reset to plane stress
    4. Calculate strain/stress

**New use case 2**
    1. Load data to E11/E22 (plane strain or stress)
    2. Check alignment and realize it shall be plane stress
    3. Reset to unconstrained strain/stress
    4. Load data to E33
    5. Align and calculate
