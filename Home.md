Welcome to the Griasdi wiki!

As of 2023-05-25 a very simple MVVM framework has been implemented comprising an application main view and a app exit validation message box:

![image](https://github.com/makersdelite/Griasdi/assets/49730186/56a7a8f3-9790-4840-ae18-c74519184a3c)

As of 2023-05-26 a simple spike has been created so far demonstrating basic usage of Griasdi-MVVM Concept.


![griasdi_mvvm_ui_as_of_20230526_1313](https://github.com/makersdelite/Griasdi/assets/49730186/99c8413b-eacd-4d24-95ac-b7bfce9c5d6a)


**add some single line edit boxes (sleb's) to a dictionary:**

```
            var sleb0 = ViewModelFactory.Get("SINGLE-LINE-EDIT-BOX") as EditBoxViewModel;
            sleb0.SetValue("Moinsen");
            this.Add(sleb0);


            var sleb1 = ViewModelFactory.Get("SINGLE-LINE-EDIT-BOX") as EditBoxViewModel;
            sleb1.SetValue("Griasdi");
            this.Add(sleb1);

            var sleb2 = ViewModelFactory.Get("SINGLE-LINE-EDIT-BOX") as EditBoxViewModel;
            sleb2.SetValue("Hi");
            this.Add(sleb2);
```

**then "render" all edit boxes to the user interface using a simple foreach-loop over the dictionary of "registered" view models:**

```
            var vmTopOffset = 200;
            var vmRunningTop = vmTopOffset;
            foreach (var childVm in this.Children)
            {
                var vm = childVm.Value as EditBoxViewModel;
                if(vm == null)
                {
                    continue;
                }

                var vx = vm.View as ViewControlBase;
                var vxNative = vx.NativeViewControl;
                vxNative.Top = vmRunningTop;
                vxNative.Left = 10;
                vxNative.Width = 300;
                vxNative.Height = 25;
                view.NativeView.Controls.Add(vxNative);

                vmRunningTop += vxNative.Height;
            }
```