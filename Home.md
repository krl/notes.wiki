Append-only finger tree!


Ok, so we start with the empty tree.

![empty tree](http://gateway.ipfs.io/ipfs/QmRS91fqYfbWbTcGkdhUSas9KdwzuAPGybPLBkg9vFD8V6/emptytree.png)

When we insert an element into the empty tree, we get a bucket with one element.

In this example, i've set bucket size to 4, for clarity.

![bucket with one element](http://gateway.ipfs.io/ipfs/QmRS91fqYfbWbTcGkdhUSas9KdwzuAPGybPLBkg9vFD8V6/bucketone.png)

Nothing surprising happens when you add three more elements.

![a full bucket](http://gateway.ipfs.io/ipfs/QmRS91fqYfbWbTcGkdhUSas9KdwzuAPGybPLBkg9vFD8V6/fullbucket.png)

As the bucket overflows though, it gets split up into a finger structure.

A finger structure keeps track of the first and the last elements in the set in constant time.

![a newly splitted off finger](http://gateway.ipfs.io/ipfs/QmRS91fqYfbWbTcGkdhUSas9KdwzuAPGybPLBkg9vFD8V6/justsplit.png)

The space between first and last elements, is 'the rest' of the sequence. At this point it's just the empty tree again.

Again, adding three more elements brings no surprises.

![a full finger](http://gateway.ipfs.io/ipfs/QmRS91fqYfbWbTcGkdhUSas9KdwzuAPGybPLBkg9vFD8V6/fullfinger.png)

This time, when we add an extra element, the full bucket gets pushed down the middle of the tree, and wrapped in a branch.

![the first branch](http://gateway.ipfs.io/ipfs/QmRS91fqYfbWbTcGkdhUSas9KdwzuAPGybPLBkg9vFD8V6/firstbranch.png)

The bucket keeps getting pushed down, until the branch is full.

![a full branch](http://gateway.ipfs.io/ipfs/QmRS91fqYfbWbTcGkdhUSas9KdwzuAPGybPLBkg9vFD8V6/fullbranch.png)

After which, it splits into a finger.

![the second finger](http://gateway.ipfs.io/ipfs/QmRS91fqYfbWbTcGkdhUSas9KdwzuAPGybPLBkg9vFD8V6/secondfinger.png)

And gets filled up in the same way

![filled up second finger](http://gateway.ipfs.io/ipfs/QmRS91fqYfbWbTcGkdhUSas9KdwzuAPGybPLBkg9vFD8V6/secondfingerfull.png)

For the next insert, we will get second-order branching.

![second order branching](http://gateway.ipfs.io/ipfs/QmVCuxBHadxP55jkdepba4SmHvzH2VDz9WppmRifYAXkGC/secondorder.png)

As this structure fills up, it will be split into a finger in the same way as before.

Since at each step down the 'spine' of the structure, another layer of branching is added, the lookups will be worst case O(log n), and best case constant time for the first and last elements.

Since the structure is append-only, no balancing is required on insert.

fin.


