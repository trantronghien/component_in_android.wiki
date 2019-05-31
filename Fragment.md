### *onAttach() in Fragment
+ Đối với SDK > 23.
`onAttach(Activity activity) ==> onAttach(Context context)`
+ Đối với SDK < 23 và fragment support  **android.support.v4.app.Fragment**.
`onAttach(Activity activity) ==> onAttach(Context context)` đối với 
+ Đối với SDK < 23 và fragment support android.app.Fragment.  thì chỉ call `onAttach(Activity activity)`