During the test, measure the time of each step:
1. **Test 1: Drop column**
    1. Table Creation
    2. Random Table Insertion for 10000 records
    3. Checkpoint   # to create on-disk storage for 10000 records
    4. Drop the last column
    5. Checkpoint
    6. Random Table Insertion for another 10000 records
    7. Checkpoint   # most important one: show the time difference
    8. Print data file size eventually  # if the dropped column is a string column, should expect ~25% space saving (if we simply have (int, int, int, string) as columns).
2. **Test 2: Drop Table**
    1. Table Creation
    2. Random Table Insertion for 10000 records
    3. Checkpoint   # to create on-disk storage for 10000 records
    4. Drop table
    5. Table Creation
    6. Random Table Insertion for another 10000 records
    7. Checkpoint   # most important one: show the time difference
    8. Print data file size eventually  # should expect ~50% space saving since 10000 records should have similar size for both tables
3. **Test 3: Table deletion**
    1. Table Creation
    2. Random Table Insertion for 10000 records
    3. Checkpoint   # to create on-disk storage for 10000 records
    4. delete the first 5000 records
    5. Checkpoint   # NOTE: We add FCM entries here in this checkpoint (different from the previous two tests)
    6. Random Table Insertion for 5000 records
    7. Checkpoint   # most important one: show the time difference
    8. Print data file size eventually  # should expect ~25% space saving since we reused 5000 records spaces (15000 records V.S. 20000 records)


