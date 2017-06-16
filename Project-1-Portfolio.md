Personal Story

After the Gaze Control group’s first few meetings I was tasked with making the Gaze Control software work with Tobii Eye alternative eye trackers. This was to provide longevity to the software as it would not rely on a single eye trackers driver which could become unsupported by our software if it was ever dramatically updated.
I was originally set with the idea that I would create drivers that would support other eye trackers working with Gaze Control, after a meeting with David we decided that it would be better for me to instead create a custom OptiKey keyboard that would be implemented as a toolbar for Gaze Control. OptiKey already supports most well-known eye trackers on the market, this would provide more eye tracker options as I was not going to be able to build a driver for everything in the time I had.
Until I started working on this project I had never attempted to modify a professional grade bit of software. This turned out to be harder that I had anticipated, the learning curve in understanding OptiKey was and in some cases still is huge. I had been used to quickly scanning through at most a dozen classes each with easy to follow methods and understanding the software to a point where I felt comfortable working on it in a matter of hours, usually less. OptiKey is different, there are masses of classes in, at beginning a hard to follow order. Most containing patterns I had not seen before or new methods that I had no idea on how they work. It was daunting, for every change I wanted to make I would spend twice as long figuring out where to make that change and even longer grasping the reasons they failed, which was not uncommon.
A simple task like changing the output of pressed keys felt like an accomplishment, I hadn’t used xaml before and it was off putting. With Emerson’s help, who had gone through similar difficulties previously I began to understand xaml and how it worked and now could edit the layout and output of keys half asleep and drunk.
When I began trying to call methods on key presses and not just change basic output xaml and the way OptiKey is coded caught me in its confusing grasp again. I knew enough about xaml to follow it’s value structure back into C# but the methods I created for key presses would either not work or keep looping over and over until the OptiKey crashed. Again, I persevered through and found out about OptiKeys functionKeys and eventhandlers to manage them. Like last time this eventually became natural and while still harder that changing output I was no longer having trouble calling methods on key presses.
All tasks I move past while working with OptiKey work in a similar way as the ones above, I struggle, I get mad that it doesn’t work, I research and dig through OptiKeys massive code base and eventually not only figure out how to do whatever I wanted to do but develop a deeper understanding of OptiKey and the foreign methods and data types it uses.
My task with implementing a custom OptiKey keyboard as a Gaze Control toolbar is still not complete so I will be continuing with this into project 2. While it’s frustrating I am glad to be working with such a large piece of software. My experience with OptiKey has grown wildly but my experience in dealing with once dauntingly difficult to understand software in general I believe has grown even larger. I now believe that when given a fully-fledged program to work on in the future I will be able to cope much better from my time working with OptiKey.
 

Evidence

Xmal

<controls:Key Grid.Row="0" Grid.Column="1" Grid.ColumnSpan="1" Grid.RowSpan="1"
                      IconImage="{StaticResource Settings}"
                      SharedSizeGroup="KeyWithSymbol"
                      Value="{x:Static models:KeyValues.MenuKeyboardKey}"/>
        <controls:Key Grid.Row="1" Grid.Column="1" Grid.ColumnSpan="1" Grid.RowSpan="1"
                      IconImage="{StaticResource DoubleLeftClick}"
                      SharedSizeGroup="KeyWithSymbol"
                      Value="{x:Static models:KeyValues.DoubleLeft}"/>
        <controls:Key Grid.Row="2" Grid.Column="1" Grid.ColumnSpan="1" Grid.RowSpan="1"
                      IconImage="{StaticResource LeftClick}"
                      SharedSizeGroup="KeyWithSymbol"
                      Value="{x:Static models:KeyValues.LeftClick}"/>
        <controls:Key Grid.Row="3" Grid.Column="1" Grid.ColumnSpan="1" Grid.RowSpan="1"
                      IconImage="{StaticResource RightClick}"
                      SharedSizeGroup="KeyWithSymbol"
                      Value="{x:Static models:KeyValues.RightClick}"/>
        <controls:Key Grid.Row="4" Grid.Column="1" Grid.ColumnSpan="1" Grid.RowSpan="1"
                      IconImage="{StaticResource Scroll}"
                      SharedSizeGroup="KeyWithSymbol"
                      Value="{x:Static models:KeyValues.Scroll}"/>
        <controls:Key Grid.Row="5" Grid.Column="1" Grid.ColumnSpan="1" Grid.RowSpan="1"
                      IconImage="{StaticResource Keyboard}"
                      SharedSizeGroup="KeyWithSymbol"
                      Value="{x:Static models:KeyValues.Keyboard}"/> 



KeyValues


public static readonly KeyValue MenuKeyboardKey = new KeyValue(FunctionKeys.MenuKeyboard);
public static readonly KeyValue DoubleLeft = new KeyValue(FunctionKeys.DoubleLeftClick);

 
Key Symbols


<BitmapImage x:Key="DoubleLeftClick" UriSource="/Resources/Icons/SVG Source Files/Double-Click-icon.png"/>
    <BitmapImage x:Key="DragAndDrop" UriSource="/Resources/Icons/SVG Source Files/Drag-and-drop-icon.png"/>
    <BitmapImage x:Key="Keyboard" UriSource="/Resources/Icons/SVG Source Files/Keyboard-icon.png"/>
    <BitmapImage x:Key="LeftClick" UriSource="/Resources/Icons/SVG Source Files/Left-Click-icon.png"/>
    <BitmapImage x:Key="RightClick" UriSource="/Resources/Icons/SVG Source Files/Right-Click-icon.png"/>
    <BitmapImage x:Key="Scroll" UriSource="/Resources/Icons/SVG Source Files/Scroll-icon.png"/>
    <BitmapImage x:Key="Settings" UriSource="/Resources/Icons/SVG Source Files/settings-icon.png"/>
 