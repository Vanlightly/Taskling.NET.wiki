# Summary
public interface IListBlockContext : IBlockContext

Inherits from IBlockContext which is responsible for Start(), Complete() and Failed() methods where the status of the block is registered.

```c#
private void ProcessBlock(IListBlockContext blockContext)
{
    try
    {
        blockContext.Start();

        foreach (var itemToProcess in blockContext.GetFailedAndPendingItems())
        {
            try
            {
                // do the processing
                // ...
                // ...

                blockContext.ItemComplete(itemToProcess);
            }
            catch(Exception)
            {
                blockContext.ItemFailed(itemToProcess);
            }
        }
    }
    catch (Exception ex)
    {
        blockContext.Failed();
        logger.Error(ex);
    }
    finally
    {
        blockContext.Complete();
    }
}
```

## Properties
### string ListBlockId

## Methods
### IEnumerable<ListBlockItem> GetAllItems()
Returns all the items of this list block so they can be processed.

### IEnumerable<ListBlockItem> GetFailedAndPendingItems()
Returns all the failed or pending items of this list block so they can be processed. When failed and/or dead blocks are reprocessed it is important to use this method if you don't want to reprocess items that were processed successfully in a previous job instance.

### void ItemComplete(ListBlockItem item)
Sets the status of an item to complete. Depending on the mode of the block context, this will be persisted immediately, periodically in mini batches or in a single batch at the end of the process.

### void ItemFailed(ListBlockItem item)
Sets the status of an item to failed. Depending on the mode of the block context, this will be persisted immediately, periodically in mini batches or in a single batch at the end of the process.

### void DiscardItem(ListBlockItem item)
Sets the status of an item to discarded. This occurs when some logic or validation applies and this item should not be processed. Depending on the mode of the block context, this will be persisted immediately, periodically in mini batches or in a single batch at the end of the process.
