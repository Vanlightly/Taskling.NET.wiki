# Summary

public interface IRangeBlockContext : IBlockContext

Inherits from IBlockContext which is responsible for Start(), Complete() and Failed() methods where the status of the block is registered.

```c#
private void ProcessBlock(IRangeBlockContext blockContext)
{
    try
    {
        blockContext.Start();

        // process the data here
        var dataToProcess = _myDataService.LoadData(blockContext.Block.RangeBeginAsDateTime(), blockContext.Block.RangeEndAsDateTime());
        // ...
        // ...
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

# Properties
## Block
Returns a RangeBlock class

# RangeBlock class
## Properties
A RangeBlock can represent DateTime, int and long types. All are stored as long but can be returned using different methods.

### string RangeBlockId
### long RangeBegin
### long RangeEnd

## Methods
### int RangeBeginAsInt()
Returns the start of the range as an int.

### int RangeBeginAsInt(int defaultIfEmptyValue)
Returns the start of the range as an int, passing in a default value if the block value is null. This is important because when a block cannot be found an empty block is returned and so the default value will be used.

### int RangeEndAsInt()
Returns the end of the range as an int.

### int RangeEndAsInt(int defaultIfEmptyValue)
Returns the end of the range as an int, passing in a default value if the block value is null. This is important because when a block cannot be found an empty block is returned and so the default value will be used.

### long RangeBeginAsLong()
Returns the start of the range as a long.

### long RangeBeginAsLong(long defaultIfEmptyValue)
Returns the start of the range as a long, passing in a default value if the block value is null. This is important because when a block cannot be found an empty block is returned and so the default value will be used.

### long RangeEndAsLong()
Returns the end of the range as a long.

### long RangeEndAsLong(long defaultIfEmptyValue)
Returns the end of the range as a long, passing in a default value if the block value is null. This is important because when a block cannot be found an empty block is returned and so the default value will be used.

### DateTime RangeBeginAsDateTime()
Returns the start of the range as a DateTime. DateTimes are stored as a long using the number of Ticks.

### DateTime RangeBeginAsDateTime(DateTime defaultIfEmptyValue)
Returns the start of the range as a DateTime, passing in a default value if the block value is null. This is important because when a block cannot be found an empty block is returned and so the default value will be used.

### DateTime RangeEndAsDateTime()
Returns the end of the range as a DateTime. DateTimes are stored as a long using the number of Ticks.

### DateTime RangeEndAsDateTime(DateTime defaultIfEmptyValue)
Returns the end of the range as a DateTime, passing in a default value if the block value is null. This is important because when a block cannot be found an empty block is returned and so the default value will be used.