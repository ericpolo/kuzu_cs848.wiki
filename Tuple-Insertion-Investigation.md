## Inserting a tuple to Node Table
Here is the Test code:
```
CREATE NODE TABLE Person2(name STRING, age INT64, PRIMARY KEY (name));
CREATE (a:Person2 {name: 'Adam2', age: 30});
CREATE (a:Person2 {name: 'Karissa', age: 40});
CREATE (a:Person2 {name: 'Zhang', age: 50});
MATCH (p:Person2) RETURN p.name AS name;
MATCH (p:Person2) RETURN p.*;
```

Here is the stack for the following query which inserts a record to Node table Person2:
**CREATE (a:Person2 {name: 'Adam2', age: 30});**
```
(gdb) where
#0  kuzu::processor::NodeInsertExecutor::insert (this=0x773a4c005070, transaction=0x564130dc9340) at /u0/m8ni/cs848/kuzu/src/processor/operator/persistent/insert_executor.cpp:91
#1  0x000056412d7ef65f in kuzu::processor::Insert::getNextTuplesInternal (this=0x773a4c005320, context=0x564130d85750) at /u0/m8ni/cs848/kuzu/src/processor/operator/persistent/insert.cpp:33
#2  0x000056412d2e356f in kuzu::processor::PhysicalOperator::getNextTuple (this=0x773a4c005320, context=0x564130d85750) at /u0/m8ni/cs848/kuzu/src/processor/operator/physical_operator.cpp:181
#3  0x000056412d880fcd in kuzu::processor::ResultCollector::executeInternal (this=0x773a4c005490, context=0x564130d85750) at /u0/m8ni/cs848/kuzu/src/processor/operator/result_collector.cpp:40
#4  0x000056412d2ffe04 in kuzu::processor::Sink::execute (this=0x773a4c005490, resultSet=0x773a4c0055c0, context=0x564130d85750) at /u0/m8ni/cs848/kuzu/src/include/processor/operator/sink.h:29
#5  0x000056412d2ff492 in kuzu::processor::ProcessorTask::run (this=0x564130e17380) at /u0/m8ni/cs848/kuzu/src/processor/processor_task.cpp:28
#6  0x000056412d385719 in kuzu::common::TaskScheduler::runTask (task=0x564130e17380) at /u0/m8ni/cs848/kuzu/src/common/task_system/task_scheduler.cpp:143
#7  0x000056412d38566f in kuzu::common::TaskScheduler::runWorkerThread (this=0x564130889dc0) at /u0/m8ni/cs848/kuzu/src/common/task_system/task_scheduler.cpp:137
#8  0x000056412d384b01 in operator() (__closure=0x56413088a128) at /u0/m8ni/cs848/kuzu/src/common/task_system/task_scheduler.cpp:11
#9  0x000056412d3864e8 in std::__invoke_impl<void, kuzu::common::TaskScheduler::TaskScheduler(uint64_t)::<lambda()> >(std::__invoke_other, struct {...} &&) (__f=...) at /usr/include/c++/11/bits/invoke.h:61
#10 0x000056412d3864ab in std::__invoke<kuzu::common::TaskScheduler::TaskScheduler(uint64_t)::<lambda()> >(struct {...} &&) (__fn=...) at /usr/include/c++/11/bits/invoke.h:96
#11 0x000056412d386458 in std::thread::_Invoker<std::tuple<kuzu::common::TaskScheduler::TaskScheduler(uint64_t)::<lambda()> > >::_M_invoke<0>(std::_Index_tuple<0>) (this=0x56413088a128) at /usr/include/c++/11/bits/std_thread.h:259
#12 0x000056412d38642c in std::thread::_Invoker<std::tuple<kuzu::common::TaskScheduler::TaskScheduler(uint64_t)::<lambda()> > >::operator()(void) (this=0x56413088a128) at /usr/include/c++/11/bits/std_thread.h:266
#13 0x000056412d386410 in std::thread::_State_impl<std::thread::_Invoker<std::tuple<kuzu::common::TaskScheduler::TaskScheduler(uint64_t)::<lambda()> > > >::_M_run(void) (this=0x56413088a120) at /usr/include/c++/11/bits/std_thread.h:211
#14 0x00007f85de9d12b3 in ?? () from /lib/x86_64-linux-gnu/libstdc++.so.6
#15 0x00007f85de64bac3 in start_thread (arg=<optimized out>) at ./nptl/pthread_create.c:442
#16 0x00007f85de6dd850 in clone3 () at ../sysdeps/unix/sysv/linux/x86_64/clone3.S:81
```

Note that:
1. each query will be transferred to the corresponding task (i.e. Insert Task). The task is initiated in this code path:
    ```
    #0  kuzu::processor::FactorizedTable::allocateFlatTupleBlocks (this=0x5572592cb230, numTuplesToAppend=1) at /u0/m8ni/cs848/kuzu/src/processor/result/factorized_table.cpp:284
    #1  0x0000557257039968 in kuzu::processor::FactorizedTable::append (this=0x5572592cb230, vectors=std::vector of length 1, capacity 1 = {...}) at /u0/m8ni/cs848/kuzu/src/processor/result/factorized_table.cpp:78
    #2  0x00005572573f8a19 in kuzu::processor::PlanMapper::mapDummyScan (this=0x7fffe214bbf0) at /u0/m8ni/cs848/kuzu/src/processor/map/map_dummy_scan.cpp:29
    #3  0x0000557256fe1f44 in kuzu::processor::PlanMapper::mapOperator (this=0x7fffe214bbf0, logicalOperator=0x5572592cf020) at /u0/m8ni/cs848/kuzu/src/processor/map/plan_mapper.cpp:77
    #4  0x00005572573d5c56 in kuzu::processor::PlanMapper::mapInsert (this=0x7fffe214bbf0, logicalOperator=0x5572592e0d40) at /u0/m8ni/cs848/kuzu/src/processor/map/map_insert.cpp:72
    #5  0x0000557256fe237a in kuzu::processor::PlanMapper::mapOperator (this=0x7fffe214bbf0, logicalOperator=0x5572592e0d40) at /u0/m8ni/cs848/kuzu/src/processor/map/plan_mapper.cpp:119
    #6  0x0000557256fe18c9 in kuzu::processor::PlanMapper::mapLogicalPlanToPhysical (this=0x7fffe214bbf0, logicalPlan=0x5572592f3530, expressionsToCollect=std::vector of length 0, capacity 0) at /u0/m8ni/cs848/kuzu/src/processor/map/plan_mapper.cpp:20
    #7  0x0000557256f68d6f in kuzu::main::ClientContext::executeNoLock (this=0x5572590ff8b0, preparedStatement=0x5572591d7c80, planIdx=0, queryID=std::optional<unsigned long> [no contained value]) at /u0/m8ni/cs848/kuzu/src/main/client_context.cpp:465
    #8  0x0000557256f67314 in kuzu::main::ClientContext::query (this=0x5572590ff8b0, query="CREATE (a:Person2 {name: 'Adam', age: 30})", encodedJoin="", enumerateAllPlans=false, queryID=std::optional<unsigned long> [no contained value]) at /u0/m8ni/cs848/kuzu/src/main/client_context.cpp:275
    #9  0x0000557256f670f3 in kuzu::main::ClientContext::query (this=0x5572590ff8b0, queryStatement="CREATE (a:Person2 {name: 'Adam', age: 30})", queryID=std::optional<unsigned long> [no contained value]) at /u0/m8ni/cs848/kuzu/src/main/client_context.cpp:258
    #10 0x0000557256f80981 in kuzu::main::Connection::query (this=0x5572591541d0, queryStatement="CREATE (a:Person2 {name: 'Adam', age: 30})") at /u0/m8ni/cs848/kuzu/src/main/connection.cpp:38
    #11 0x0000557256be24c5 in kuzu::main::EmbeddedShell::processInput (this=0x7fffe214c4f0, input="CREATE (a:Person2 {name: 'Adam', age: 30});") at /u0/m8ni/cs848/kuzu/tools/shell/embedded_shell.cpp:276
    #12 0x0000557256be2c34 in kuzu::main::EmbeddedShell::run (this=0x7fffe214c4f0) at /u0/m8ni/cs848/kuzu/tools/shell/embedded_shell.cpp:349
    #13 0x0000557256c48ea3 in main (argc=2, argv=0x7fffe214d7b8) at /u0/m8ni/cs848/kuzu/tools/shell/shell_runner.cpp:197
    ```
    PlanMapper::mapInsert is the entry point that initializes the Insert Task.

    You can see that the last function in this stack is allocateFlatTupleBlocks, which is where it allocates spaces for newly inserted tuples (in memory). Here is what this function does internally
    ```
        - It will allocate spaces based on whether the current block is filled and needs allocation (call function flatTupleBlockCollection->needAllocation())
        - If no allocation is needed, it will decrease the free size of the last block by:
            block->freeSize -= numTuplesToAppendInCurBlock * numBytesPerTuple;
            block->numTuples += numTuplesToAppendInCurBlock;
            numTuplesToAppend -= numTuplesToAppendInCurBlock;
    ```
    ERICTODO: 1. This may need some modification for FSM.

              2. Check if the given block is allocated thread-only or in shared memory. This depends if the space of block is shared by multiple threads.

    2. There are two types of tables: Node table and Relation table. As you can see in the function Insert::getNextTuplesInternal:
    ```
    bool Insert::getNextTuplesInternal(ExecutionContext* context) {
        if (!children[0]->getNextTuple(context)) {
            return false;
        }
        for (auto& executor : nodeExecutors) {
            executor.insert(context->clientContext->getTx());
        }
        for (auto& executor : relExecutors) {
            executor.insert(context->clientContext->getTx());
        }
        return true;
    }
    ```
    There are 2 for loops to handle different types of tables.

    3. NodeTable::insert actually does the insert action. Here is its call stack:
    ```
    kuzu::storage::NodeTable::insert
        -> Validate if NodeIdSelectionVector[0] is null.
            -> return if null
        -> call transaction->getLocalStorage()->getLocalTable() to get the LocalTable (either LocalNodeTable or LocalRelTable) object by transaction.
            -> it searched an unordered_map named tables using passed-in tableID and return object.
                -> if not exist in the map, call clientContext.getStorageManager()->getTable to load its information
                    -> create a lock_guard
                    -> check unordered_map tables in StorageManager to see if corresponding tableId exists
                        -> This is in KU_ASSERT, so I guess we must already load this table from disk/catalog sometimes before.
                    -> return tables[tableId].get()
                -> use loaded information to create an in-memroy object LocalRelTable and save it in tables.
            Note here that returned object is either a LocalNodeTable or LocalRelTable    <- so insert into local table first.
        -> call NodeTable::validatePkNotExists to validate primary key conflict.
            -> it calls pkIndex->lookup to search primary key index for conflict.
        -> call LocalNodeTable::insert to insert tuple into LocalNodeTab
            -> Call hashIndex->insert to insert new primary key to primary key index.
            -> Call NodeGroupCollection::append to append tuple to NodeGroup
                -> Create a nodeGroup if nodeGroups is empty
                -> while (numRowsAppended < numRowsToAppend):
                    -> take out lastNodeGroup
                    -> append a new nodeGroup if last node group is nullptr or isFull
                    -> calculate numToAppendInNodeGroup based on lastNodeGroup->getNumRowsLeftToAppend()
                    -> Call lastNodeGroup->append to append tuple
                        -> Create a new ChunkedNodeGroup if chunkedGroup is empty
                        -> while (numRowsAppended < numRowsToAppend):
                            -> take out lastChunkedGroup
                            -> append new ChunkedNodeGroup if lastChunkedGroup is nullptr or isFullOrOnDisk
                                -> ChunkedNodeGroup has residencyState to track if it is IN_MEMORY or ON_DISK
                                -> calculate numRowsToAppendInGroup by lastChunkedGroup->getNumRows()
                                -> Call lastChunkedGroup->append to append tuples
                                    -> For each column chunk:
                                        -> chunk->getData().append(columnVector, selVector)
                                            NOTE: Here, each column chunk has different data type, following stack is shown for STRING column chunk (StringChunkData)
                                            -> for each value in selVector:
                                                -> set isNull
                                                -> update current StringChunkData's numValues by string length
                                                -> setValueFromString(kuString.getAsStringView(), dstPos);
                                                    -> Insert value into DictionaryChunk
                                                        -> find given string value in the indexTable
                                                        -> if enable_compression and found in index, return found->index
                                                        -> Call string->DataChunk->resize if leftSpace is not enough to store given val
                                                        -> memcpy data into stringDataChunk->getData() + startOffset
                                                        -> Get the current index from offsetChunk
                                                            -> I guess they use another chunk to store offset of each string since string has variable length
                                                        -> if offsetChunk is full, resize it
                                                        -> Save (startOffset, index) in offsetChunk
                                                        -> Update NumValues of offsetChunk
                                                        -> if enable_compression, insert index into indexTable
                                                        -> return index
                                                        ERICTODO: We may need to also manage data for these sub-level Chunks (i.e. DictionaryChunk, stringDataChunk, offsetChunk)
                                                    -> indexColumnChunk->setValue<DictionaryChunk::string_index_t>(index, pos)
                                            NOTE: following stack is shown for a INT column chunk which is simply ColumnChunkData
                                            -> ColumnChunkData::append
                                                -> ColumnChunkData::copyVectorToBuffer
                                                    -> calculate bufferToWrite to determine where to start writing data
                                                        (gdb) p *vectorDataToWriteFrom
                                                        $96 = 30 '\036'
                                                    -> memcpy(bufferToWrite, vectorDataToWriteFrom + pos * numBytesPerValue, numBytesPerValue);
                                                    -> Update null arrays of this value
        -> Write WAL if needed
        -> Update hasChanges to be true
    ```



## Inserting a tuple to REL Table
Here is my test code:
```
CREATE NODE TABLE Person(name STRING, age INT64, PRIMARY KEY (name));
CREATE REL TABLE Follows(FROM Person TO Person, since INT64);
CREATE (a:Person {name: 'Adam', age: 30}), (b:Person {name: 'Karissa', age: 40}), (c:Person {name: 'Zhang', age: 50});
COPY Follows FROM "/u0/m8ni/example_db_input/follow.csv";
MATCH (p:Person) RETURN p.name AS name;
MATCH (p:Person) RETURN p.*;
```

1. To create multiple nodes in the same query, you have write in this form:
    ```
    CREATE (a:Person {name: 'Adam', age: 30}), (b:Person {name: 'Karissa', age: 40}), (c:Person {name: 'Zhang', age: 50});
    ```
    By inspecting the code, each Person (a, b, c) will call NodeTable::insert once to insert one tuple. However, all three tuples will be saved inside the same NodeGroup, ChunkedNodeGroup, and DataChunk for each columns

2. The whole LocalNodeTable cache made me consider: how caches between connections are synced?
    ```
    - For example, postgres support you connnect to one database by calling psql twice from different terminals. Each psql process will be assigned a worker thread to manage its incoming transaction and queries.
    - postgres' Cache are mostly instance level, meaning shared by multiple worker threads.
   Seems like you cannot connect multiple clients to Kuzu using CLI, meaning no multiple sessions supported.
    - i.e. if you call "kuzu ~/data" from two terminals, second one will fail with following errors:
        IO exception: Could not set lock on file : /u0/m8ni/test_db/.lock
        See the docs: https://docs.kuzudb.com/concurrency for more information.
   However, since kuzu has python interface, I guess we might be able to initiate multiple connections there?
    - ERICTODO: Figure this out. Will be important for our benchmark design.
        - ERICDONE: Just checked this website: https://docs.kuzudb.com/concurrency/ which explains how kuzu handle concurrency. Two main points:
            1. Only one READ-WRITE object can be created at the same time.
            2. You could start multiple threads in python and each obtain a connection to the same READ-WRITE kuzu database object to write to data concurrently.
    ```
    Therefore, we could write our benchmark simply using python interfaces for multi-threading scenario if necessary

3. Notice that creating a REL table does not trigger breakpoint in NodeTable::insert. That means the catalog that records table info is not in form of NodeTable.

    - This is interesting since relational database such as Postgres use relation to track relation meta informations (i.e. pg_class to record basic meta info of all relations).

        ERICTODO: Check if it is saved in the form of NodeCheck probably?

4. ERICTODO: Need to figure out the query to insert tuple into REL TABLE. Tried following:
    ```
    CREATE (a:Person {name: 'Adam'})-[:Follows {since: 2021}]->(b:Person {name: 'Karissa'});
    CREATE (a)-[:Follows {since: 2021}]->(b);
    ```
    Now, from kuzu official document, we could only use COPY to bulk insert into REL table.
    ERICDONE: Here is the query after checking with friends from kuzu:
    ```
    MATCH (u1:Person), (u2:Person)
    WHERE u1.name = 'Adam' AND u2.name = 'Noura'
    CREATE (u1)-[:Follows {since: 2011}]->(u2);
    ```
5. When executing COPY query, it does not trigger the breakpoint in NodeTable::insert.
    ERICTODO: Check what the copy does probably?

Further test codes:
```
CREATE NODE TABLE Person(name STRING, age INT64, PRIMARY KEY (name));
CREATE REL TABLE Follows(FROM Person TO Person, since INT64);
CREATE (a:Person {name: 'Adam', age: 30}), (b:Person {name: 'Karissa', age: 40}), (c:Person {name: 'Zhang', age: 50});
CREATE (u:Person {name: 'Noura', age: 55});
MATCH (u1:Person), (u2:Person)
WHERE u1.name = 'Adam' AND u2.name = 'Noura'
CREATE (u1)-[:Follows {since: 2011}]->(u2);
```

Here are breakpoints I used in gdb
```
b kuzu::storage::RelTable::insert
b kuzu::processor::Insert::getNextTuplesInternal
```

Here is the main entry to insert a tuple to RELATION Table:
```
void RelTable::insert(Transaction* transaction, TableInsertState& insertState)
    ->  LocalRelTable::insert
        -> NodeGroup::append
            -> ChunkedNodeGroup::append
                -> For each chunk in chunks:  // chunks here represents columns of rel table
                    -> InternalIDChunkData::append // 1st-3rd column are InternalIDChunk
                        -> copyVectorToBuffer
                    ->  ColumnChunkData::append     // 4th column is simply ColumnChunkData
                        -> copyVectorToBuffer
                    NOTE: Here, 4 columns of a relation table represents: ID of FROM node, ID of TO node, ID of the Rel tuple, and The attribute/property of relation "since"
        -> Update fwdIndex and bwdIndex to show newly inserted relation tuple
    -> Write WAL if needed
    -> Update hasChanges to true to indicate new changes to this table
```


