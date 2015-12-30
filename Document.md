1. **EventManager Members**

   **Field**:

    _protected final Activity activity_

    Des: Represent the activity that current event manager attached to.

   **Constructor**:

       _protected EventManager(Activity activity)_

       Des: The only provided constructor with one parameter of Activity type.

2. **EventAnnotation Members**

       _@IdRes int value_

       Des: Default annotation member, view id of the view that register the handler to. Required.
       
       _EventType eventType_

       Des: Event type. Optional. Default value is EventType.OnClick.

3. **EventType Members**

       _AdapterView_OnItemClick_

       _AdapterView_OnItemLongClick_

       _AdapterView_OnItemSelected_

       _AdapterView_OnNothingSelected_

       _CompoundButton_OnCheckedChanged_

       _OnClick_

       _OnCreateContextMenu_

       _OnDrag_

       _OnFocusChange_

       _OnGenericMotion_

       _OnHover_

       _OnKey_

       _OnLongClick_

       _OnTouch_

       _RadioGroup_OnCheckedChanged_
