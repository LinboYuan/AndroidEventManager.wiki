    
##Document
1. **CommonEventManager Members**

   **Field**:

       * _protected final Activity activity_

       Des: Represent the activity that current event manager attached to.

   **Constructor**:

       * _protected EventManager(Activity activity)_

          Des: The only provided constructor with one parameter of Activity type.
    
   **Inner Types**:

       * _EventArgs_

          Des: Base class of all event args class. Argument type of: **_OnClick_**, **_OnLongClick_**.

       * _ContextMenuEventEventArgs_
       
          Des: Base class of all event args class. Argument type of: **_OnCreateContextMenu_**.

       * _DragEventEventArgs_
       
          Des: Base class of all event args class. Argument type of: **_OnDrag_**.

       * _FocusChangeEventEventArgs_
       
          Des: Base class of all event args class. Argument type of: **_OnFocusChange_**.

       * _GenericMotionEventEventArgs_
       
          Des: Base class of all event args class. Argument type of: **_OnGenericMotion_**, **_OnHover_**, **_OnTouch_**.

       * _KeyEventEventArgs_
        
          Des: Base class of all event args class. Argument type of: **_OnKey_**.

       * _ContextMenuEventEventArgs_
        
          Des: Base class of all event args class. Argument type of: **_OnCreateContextMenu_**.

2. **FullEventManager Members**

   **Description**:
   
     Inherits from **_CommonEventManager_**.
    
   **Inner Types**:

       *  _AdapterViewEventArgs_
       
          Des: Base class of all event args class. Argument type of: **_AdapterView_OnItemClick_**, **_AdapterView_OnItemLongClick_**, **_AdapterView_OnItemSelected_**, **_AdapterView_OnNothingSelected_**.

       *  _RadioGroupEventArgs_
       
          Des: Base class of all event args class. Argument type of: **_RadioGroup_OnCheckedChanged_**.

       *  _CompoundButtonEventArgs_
       
          Des: Base class of all event args class. Argument type of: **_CompoundButton_OnCheckedChanged_**.

       *  _TimePickerEventArgs_
       
          Des: Base class of all event args class. Argument type of: **_TimePicker_OnTimeChanged_**.

       * _SeekBarEventArgs_
       
          Des: Base class of all event args class. Argument type of: **_SeekBar_OnProgressChanged_**, **_SeekBar_OnStartTrackingTouch_**, **_SeekBar_OnStopTrackingTouch_**.

       * _RatingBarEventArgs_
       
          Des: Base class of all event args class. Argument type of: **_RatingBar_OnRatingChanged_**.
    
3. **EventAnnotation Members**

       * _@IdRes int value_

          Des: Default annotation member, view id of the view that register the handler to. Required.
       
       * _EventType eventType_

          Des: Event type. Optional. Default value is EventType.OnClick.

4. **EventType Members**

       * _AdapterView_OnItemClick_

       * _AdapterView_OnItemLongClick_

       * _AdapterView_OnItemSelected_

       * _AdapterView_OnNothingSelected_

       * _CompoundButton_OnCheckedChanged_

       * _OnClick_

       * _OnCreateContextMenu_

       * _OnDrag_

       * _OnFocusChange_

       * _OnGenericMotion_

       * _OnHover_

       * _OnKey_

       * _OnLongClick_

       * _OnTouch_

       * _RadioGroup_OnCheckedChanged_
       
       * _CompoundButton_OnCheckedChanged_
       
       * _TimePicker_OnTimeChanged_
       
       * _SeekBar_OnProgressChanged_
       
       * _SeekBar_OnStartTrackingTouch_
       
       * _SeekBar_OnStopTrackingTouch_
       
       * _RatingBar_OnRatingChanged_
