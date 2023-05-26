Welcome to the Griasdi wiki!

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