Welcome to the Griasdi wiki!

***
What is Griasdi-MVVM all about? It is a learning experiment about developing another MVVM approach based on Windows Forms from scratch to basically enable large Windows desktop resp. hybrid apps. Each step will be documented within this wiki. Therefore intentionally success and failure live side by side.
***
Guess I had a clown for breakfast the other day when it comes of thinking about the repo resp. application name. Griasdi - "Griass Di" - derives from "Grüsse Dich" literally a translation for "greet you" - and is derived from bavarian german tongue for "hello", "hi". Therefore I do strongly hope that everyone recognizes this repo project as an educational prototyping project. GriasdiWinFormApp and related stuff is not for production at all. It is more a nice playground for some experiments. By the way: Visual Studio 2022 community edition has been used to create the app at the first place for development and pushing the stuff towards github. This is all private and non-commercial. All mentioned brand resp. product names are the property of the respective brand and product name owners and are only used for a more concise communication of ideas.

***
_Links resp. URLs to external resources are marked with (ext.) for external like this link about [MVVM (ext.)](https://en.wikipedia.org/wiki/Model%E2%80%93view%E2%80%93viewmodel). Unfortunately when jumping to an external link this does not open a new browser window or tab page on one's browser. Therefore to get back to this wiki one have to use the back button of the browser._
***
**Possible added value so far**: Learning how to structure a 'large' or 'larger' Windows desktop project based on classic .NET Windows Forms UX technology and C# using MVVM - UI Pattern by means of creating tons of separate Visual Studio projects within a solution e.g. establishing very common library projects (.dlls) like `Griasdi.Commons` or `Griasdi.Helpers.StringHelpers` that could provide value in 'derived' or 'specialized' Visual Studio projects that use these common libraries avoiding the annoying 'circular reference' issue. `Griasdi.Commons` for example hosts the very base class `GriasdiBase` that is used every where in the solution and therefore should guarantee a smooth integration of current and future simple up to complex ideas and concepts and its implementations.
 
***
**Overview Griasdi-MVVM: **M**odel, **V**iew, **V**iew**M**odel**

**Model**
Not implemented yet. No ideas, no conceptuals about models so far. Except a vague idea of using [DTO's (ext.)](https://en.wikipedia.org/wiki/Data_transfer_object) (=**D**ata **T**ransfer **O**bject) with some methods, therefore a kind a [POCO (ext.)](https://en.wikipedia.org/wiki/Plain_old_CLR_object) (=**P**lain **O**ld **CLR** **O**bject) but also tending to become [anemic (ext.)] (https://en.wikipedia.org/wiki/Anemic_domain_model) pure data models accepting to employ a kind of an anti-pattern approach.

**View**
Some primitives and one single composite view has been implemented so far. Distinction is made between Windows Forms as 'native views' resp. 'native view controls' and custom views that simply store a native view or control as a reference in a member variable.

**ViewModel**
At the moment the most 'noisy' part of the evolving mvvm - approach however also the most messy area of all. A real virtual construction site. Therefore refactoring on a daily basis takes place. Personally I'm tending to replace or add internally the wording Model of ViewModel with Management - ViewManagement or ViewModelManagement (MV2MV), because of it's main purpose I detected so far: managing complexity of a large UI/UX based app. 
***

***
HAVE FUN.
***
***
**As of 2023-05-30 Conceptual: Ok, next step was obvious: open the given URL by simply using Process.Start Edge browser**

![griasdi-mvv-ui-very-first-spike-tradefair-exhibitor-concept-with-web-url-box-open-url-composite-20230530-0833](https://github.com/makersdelite/Griasdi/assets/49730186/167243b1-05d5-4625-abb5-5289e7117ae6)

Within corresponding event handler `Button_ViewModelClicked()` one have simply replaced the existing handler using an appropriate process helper to fire-up Edge web browser for showing the URL using code like this:

```
namespace Griasdi.Mvvms.ViewModels.Edits.COMPOSITES
{
    public class LabeledWebUrlBoxViewModel: LabeledSingleLineEditBoxCompositeViewModel
    {
        public LabeledWebUrlBoxViewModel()
        {
        }

        public override void Build()
        {
            base.Build();
            this.Button.SetValue("Go");
            this.Button.ViewModelClicked += this.Button_ViewModelClicked;

        }

        private void Button_ViewModelClicked(object sender, GriasdiEventArgs e)
        {
            var url = this.EditBox.GetValue();
            ProcessHelper.OpenUrlWithEdgeBrowser(url);
        }
    }
}
```

By the way: Process.Start has been encapsulated in a brand new helper class 'ProcessHelper' that resides in a completely separate VisualStudio project resp. library / assembly and is therefore reusable everywhere in the solution. Simple add a project reference to it and one is ready to go.

```
namespace Griasdi.Helpers.ProcessHelpers
{
    public static class ProcessHelper
    {
        public static void OpenUrlWithEdgeBrowser(string url)
        {
            //https://stackoverflow.com/questions/71660608/open-edge-in-a-new-process-and-kill-it-again
            #region method exit strategy
            if (url == null)
            {
                return;
            }
            if (url != null && url.Trim().Length == 0)
            {
                return;
            }
            #endregion
            try
            {
                Process p = new Process();
                var args = @"--new-window ###weburl###";
                var argsRefined = args.Replace("###weburl###", url);
                p.StartInfo.FileName = @"C:\Program Files (x86)\Microsoft\Edge\Application\msedge.exe";
                p.StartInfo.Arguments = argsRefined;
                p.Start();
            }
            catch (Exception ex)
            {
                //Todo: appropriate exception handling
            }
        }
    }
}
```

Upcoming ideas regarding this view model:
- open a web page within application using the new WebView2 - control that I'm considering as a kind of successor of the beloved classic WebBrowser control that is based on IE technologie. WebView2 is an Edge resp. Chromium technology based WebBrowser control that provides an asynchronous JavaScript driven programming model. So, one have to know some basic JavaScript to cooperate with this new control but it is really worth it.

- I'm still missing a notification or messaging system foundation to communicate over and with. Kind a pub/sub - system because I really want to get rid of discrete event programming like `this.Button.ViewModelClicked ` - event. My basic idea is from an implementers view simply to connect to a common notification infrastructure like this broadcast-ish async pseudo code:

```
public class FooIntercommReceiverA:AnyIncommEnabledBaseClass
{

public FooIntercommReceiverA()
{
   this.Intercomm.Participant.Uid = "A9303X9393XABXAEAD3930";
   Griasdi.Intercomm.NotificationReceived += NotificationReceived;
}

#region event handler to get properly informed
public async Task<bool> NotificationReceived(GriasdiNotification notification)
{
bool retVal = false;
if(notification.Receiver.Uid == this.Intercomm.Participant.Uid) 'e.g. "A9303X9393XABXAEAD3930"
{
    //do all the stuff
    var notificationCommand = notification.Command.Text;
    if(notificationCommand.Trim().ToUpper() == 'SHOW-URL-BY-EDGE-WEBBROWSER')
    {
        var url = notification.Command.Param.Text;  //e.g. https://en.wikipedia.org/wiki/English_language
        await ProcessHelper.OpenEdgeWebBrowserAsync(url);
    }
}
}
#endregion
return retVal;
}
```

Todo: I've to figure out some appropriate messaging / notification frameworks that could do the job.


***


**As of 2023-05-30 Conceptual: A very quick proof of concept based on SingleLineEditBoxCompositeViewModel' that has been introduced yesterday as a more complex composite view model. Is it possibile to derive a specialized class 'LabeledWebUrlBoxViewModel' that is capable to intercept a button click on 'GO' button and later fire-up a browser showing the given url ?**

![griasdi-mvv-ui-very-first-spike-tradefair-exhibitor-concept-with-web-url-box-composite-20230530-0753](https://github.com/makersdelite/Griasdi/assets/49730186/d7e57b47-7911-4eb0-956a-fdab534a9ad5)

Result so far: just a no-brainer. Simple derive from SingleLineEditBoxCompositeViewModel to enjoy basic functionality, hook up to view model clicked event resp. button clicked event and provide the new class resp. object to the factory builder. Dead easy. 5 minutes. Not so bad. Ok, one longer part was necessary because of lacking `GetValue() `- method that was not implemented yet through all relevant base classes up-stream from native WindowsForms `TextBox.Text` property to the consuming `this.EditBox.GetValue()` method.

```
namespace Griasdi.Mvvms.ViewModels.Edits.COMPOSITES
{
    public class LabeledWebUrlBoxViewModel: LabeledSingleLineEditBoxCompositeViewModel
    {
        public LabeledWebUrlBoxViewModel()
        {
        }
        public override void Build()
        {
            base.Build();
            this.Button.SetValue("Go");
            this.Button.ViewModelClicked += this.Button_ViewModelClicked;

        }
        private void Button_ViewModelClicked(object sender, GriasdiEventArgs e)
        {
            MessageBox.Show(this.EditBox.GetValue());
        }
    }
}
```

'Register' the brand new WebUrlBox within Factory builder `ViewModelFactory` in a two-step approach like this:

step 1: Add a wrapper method to hide complexity for implementer

```
public static EditBoxViewModel GetWebUrlBox(string name, string caption, string value)
        {
            EditBoxViewModel retVal = null;
            #region method exit strategy
            if (name == null)
            {
                return retVal;
            }
            if (name.Trim().Length == 0)
            {
                return retVal;
            }
            #endregion
            var vm = ViewModelFactory.Get("LABELED-WEB-URL-BOX") as EditBoxViewModel;
            vm.Name = name.Trim().ToUpper();
            vm.SetCaption(caption);
            vm.SetValue(value);
            retVal = vm;
            return retVal;
        }
```

step 2: Add a new switch case to the Get-method() using e.g. 'LABELED-WEB-URL-BOX' as lookup key name:

```
 public static ViewModelBase Get(string name)
        {
            ViewModelBase retVal = null;
            #region method exit strategy
            if (name == null)
            {
                return retVal;
            }
            if(name.Length == 0)
            {
                return retVal;
            }
            #endregion
            var nameRefined = name.Trim().ToUpper();
            switch (nameRefined)
            {
                case "SINGLE-LINE-EDIT-BOX":
                    retVal = new SingleLineEditBoxViewModel();
                    break;
                case "MULTI-LINE-EDIT-BOX":
                    retVal = new MultiLineEditBoxViewModel();
                    break;
                case "STANDARD-BUTTON":
                    retVal = new StandardButtonViewModel();
                    break;
                case "LABELED-DEEP-SINGLE-LINE-EDIT-BOX":
                    retVal = new LabeledSingleLineEditBoxCompositeViewModel();
                    break;
                case "LABELED-WEB-URL-BOX":
                    retVal = new LabeledWebUrlBoxViewModel();
                    break;

                default:
                    break;
            }
            retVal.Build();
            return retVal;
        }
```

Consuming part within sample 'demo' app 'GreetingTranslatorApp' in class [GreetingTranslatorOverviewViewModel](https://github.com/makersdelite/Griasdi/blob/05c94934e92cf410ad0d8b33f3c46d53eb2d00c3/PLAYGROUNDS/TRADEFAIRS/APPS/Griasdi.Apps.GreetingTranslatorApps/MVVMS/VIEWMODELS/GreetingTranslatorOverviewViewModel.cs) is simple as this:

```
 var webBox0 = ViewModelFactory.GetWebUrlBox("WEB-URL-WIKI-ENGLISH-LANGUAGE", "Wikipedia about english language", "https://en.wikipedia.org/wiki/English_language");
 vmInfoPart.Add(webBox0);
```
_**Please keep in mind** that GreetingTranslatorApp is only an arbitrary sample app that implements the idea of an industrial trade fair exhibitor booth whereas Griasdi-MVVM resp. GriasdiWinFormApp is acting like an organizing trade fair host who provides buildings, basic services, security, catering to name a few. Because of this 'industrial trade fair idea' a playground area has been established the other day that comprises the TRADEFAIRS folder representing implementations of this concept. Therefore at the moment you will find two very basic sample apps based on trade fair idea. The another one is 'OcrEngineApp' that acts like a completely different 'trade fair exhibitor booth' on the same exhibition platform that perhaps hosts an ocr engine application side-by-side with other apps within Griasdi-MVVM 'exhibition' resp. app ecosystem._

***

**As of 2023-05-29 Conceptual: Introducing a composite style EditBox with label and a button of type 'LabeledSingleLineEditBoxCompositeViewModel' for later use**

![griasdi-mvv-ui-very-first-spike-tradefair-exhibitor-concept-with-editbox-composite-20230529-1859](https://github.com/makersdelite/Griasdi/assets/49730186/b513abc9-b35b-4f35-8ab8-14bc8eb967fb)

The very first version of resulting implementation is pretty ugly and weired but does the trick:

``` 
namespace Griasdi.Mvvms.ViewModels.Edits.COMPOSITES
{
    public class LabeledSingleLineEditBoxCompositeViewModel : EditBoxViewModel
    {
        #region properties
        public EditBoxViewModel EditBox { get; set; }
        public ButtonViewModel Button { get; set; }
        public EditBoxViewModel Label { get; set; }
        #endregion


        public LabeledSingleLineEditBoxCompositeViewModel() 
        {
        }

        public override void Build()
        {
            var vm = new ThreePanelViewModel();
            vm.SetHeight(22);
            vm.Build();
            this.Add("THREE-PANEL-VIEW-MODEL",vm);

            var label = new SingleLineEditBoxViewModel();
            label.Build();
            label.SetValue("Label");
            label.SetLocked();
            label.SetBorderHidden();
            this.Label = label;

            vm.SetPanel0Top(1);
            vm.SetPanel0Left(0);
            vm.SetPanel0Width(200);
            vm.SetPanel0Height(22);
            vm.SetPanel0(label);

            var editBox = new SingleLineEditBoxViewModel();
            editBox.Build();
            this.EditBox = editBox;

            vm.SetPanel1Top(1);
            vm.SetPanel1Left(vm.Panel0.GetLeft() + vm.Panel0.GetWidth());
            vm.SetPanel1Width(275);
            vm.SetPanel1Height(22);
            vm.SetPanel1(editBox);

            var button = new StandardButtonViewModel();
            button.Build();
            button.SetValue("...");
            this.Button = button;

            vm.SetPanel2Top(0);
            vm.SetPanel2Left(vm.Panel1.GetLeft()+vm.Panel1.GetWidth());
            vm.SetPanel2Width(50);
            vm.SetPanel2Height(24);
            vm.SetPanel2(button);

            var view = vm.View as ThreePanelViewControl;
            this.SetView(view);
        }

        public override void SetValue(string value)
        {
            var vm = this.EditBox;
            if(vm == null)
            {
                return;
            }

            var view = vm.View as SingleLineEditBoxViewControl;
            if(view == null)
            {
                return;
            }
            view.SetValue(value);
        }

        public override void SetCaption(string value)
        {
            var vm = this.Label;
            if (vm == null)
            {
                return;
            }

            var view = vm.View as SingleLineEditBoxViewControl;
            if (view == null)
            {
                return;
            }
            view.SetValue(value);
        }
       
        public override void Render()
        {
            var vmt = this.Children["THREE-PANEL-VIEW-MODEL"];
            if(vmt == null)
            {
                return;
            }
            foreach (var childVm in vmt.Children)
            {
                var vm = childVm.Value as PanelViewModel;
                #region loop continue strategy
                if (vm == null)
                {
                    continue;
                }


                var vmpv = vm.View as ViewControlBase;
                var vmpvx = vmpv.NativeViewControl;

                var vmpvxPanel = vmpvx as Panel;
                vmpvxPanel.BorderStyle = BorderStyle.None;

                if (vm.Children == null)
                {
                    continue;
                }
                #endregion
                foreach (var childPanel in vm.Children)
                {
                    var vmtx = childPanel.Value as ViewControlViewModelBase;
                    #region loop continue strategy
                    if (vmtx == null)
                    {
                        continue;
                    }
                    #endregion
                    vmtx.Render();
                    var vx = vmtx.View as ViewControlBase;
                    var vxNative = vx.NativeViewControl;
                    vx.SetTop(0);
                    vx.SetLeft(0);
                    if (vmtx is MultiLineEditBoxViewModel)
                    {
                        vx.SetWidth(vmpv.GetWidth() -1);
                        vx.SetHeight(125);
                    }
                    else
                    {
                        if (vmtx is SingleLineEditBoxViewModel)
                        {
                            vx.SetWidth(vmpv.GetWidth() - 0);
                            //vx.SetHeight(20);
                        }
                        if (vmtx is ButtonViewModel)
                        {
                            vx.SetWidth(vmpv.GetWidth() - 5);
                            vx.SetHeight(vmpv.GetHeight()-0);
                        }
                    }
                    vmpvx.Controls.Add(vxNative);
                }
                //vm.Render();
            }
        }
        
    }
}

```

Three main parts could be identified: 

1. Properties section to register member variables Label, EditBox, Button
2. Build-Method to 'register' all parts in proper order and set some attributes
3. Render()-method that implements the specific 'know-how' about 'drawing' the subsequent and nested control set to the screen. Of course simply adding native view controls like panels, buttons, TextBoxs to the controls collection of its parent host controls. Render()-method then will be executed by Griasdi-MVVM when it is time to do so.

***

**As of 2023-05-28 Conceptual: Nice, as a kind of proof of concept a completely different exhibitor app 'OcrEngineApp' has been created and added to the nested rendering tree. Voilà ! Seems to be added properly. Different content fields and a button.**

![griasdi-mvv-ui-very-first-spike-tradefair-exhibitor-with-another-exhibitor-booth-concept-20230528-1724](https://github.com/makersdelite/Griasdi/assets/49730186/157c33f2-c13d-4929-b985-19716d0da1cf)

Simply add the new app resp. exhibitor booth to the main view model dictionary of GriasdiAppMainViewModel:

```
            #region very first try to "inject" an external app logic of type "exhibitor" following tradefair idea to the mvvm platform
            var exhibitor0 = new GreetingTranslatorApp();
            exhibitor0.Build();
            var vmExhibitor0 = exhibitor0.ViewModel;
            this.Add(vmExhibitor0);

            var exhibitor1 = new OcrEngineApp();
            exhibitor1.Build();
            var vmExhibitor1 = exhibitor1.ViewModel;
            this.Add(vmExhibitor1);
            #endregion
```

At the moment there are two separate projects defined within PLAYGROUND/TRADEFAIRS/APPS

![griasdi_trade_fair_mvvm_concept_idea_with_different_exhibitor_apps_as_separate_projects_as_of_20230528_1731](https://github.com/makersdelite/Griasdi/assets/49730186/c5fed65c-d1ff-4c96-9ab7-ce544f5ed5ea)

***

**As of 2023-05-28 Conceptual: Ok, here is the very first spike showing an app module of a sample exhibitor - app 'GreetingTranslatorApp' based on the forementioned industrial trade fair idea**

"Hi, what is Griasdi-MVVM all about ?" - "Oh, it works like an industrial trading fair where the main actors are Griasdi-MVVM as operational host, individual apps as exhibitors and users as visitors. Dead simple."

![griasdi-mvv-ui-very-first-spike-tradefair-exhibitor-concept-20230528-1452](https://github.com/makersdelite/Griasdi/assets/49730186/d1b9a79b-88d8-4c85-bcb7-4d6968b4626f)

To get this spike result a PLAYGROUND area has been established and some classes that derive from GriasdiBase and ViewModelBase to name a few. Some refactoring took place: 

```
namespace GriasdiWinFormApp.MVVMS.VIEWMODELS
{
    public class GriasdiAppMainViewModel:ViewViewModelBase
    {
        public GriasdiAppMainViewModel()
        {
        }

        public override void Build()
        {
            var view = new GriasdiAppMainView();
            view.Build();
            this.SetView(view);
            this.RegisterEvents();

            #region very first try to "inject" an external app logic of type "exhibitor" following tradefair idea to the mvvm platform
            var exhibitor0 = new GreetingTranslatorApp();
            exhibitor0.Build();
            var vmExhibitor0 = exhibitor0.ViewModel;
            this.Add(vmExhibitor0);
            #endregion

            //temp render section
            if (this.Children == null)
            {
                return;
            }
            var vmTopOffset = 10;
            var vmRunningTop = vmTopOffset;
            foreach (var childVm in this.Children)
            {
                var vm = childVm.Value as ViewControlViewModelBase;
                if(vm == null)
                {
                    continue;
                }

                #region run specific Render() - method of viewmodel in scope
                vm.Render();
                #endregion

                var vx = vm.View as ViewControlBase;
                var vxNative = vx.NativeViewControl;
                vxNative.SetTop(vmRunningTop);
                vxNative.SetLeft(10);
                vxNative.SetWidth(750);


                if (vm is MultiLineEditBoxViewModel)
                {
                    vxNative.SetHeight(125);
                }
                else
                {
                    if (vm is SingleLineEditBoxViewModel)
                    {
                        vxNative.SetHeight(22);
                    }
                    if(vm is ButtonViewModel) 
                    {
                        vxNative.SetHeight(50);
                    }
                }
                view.NativeView.Controls.Add(vxNative);
                vmRunningTop += vxNative.Height + 5;
            }
            

        }
```

where the main change is to setup or reference an external exhibitor app:

```
            #region very first try to "inject" an external app logic of type "exhibitor" following tradefair idea to the mvvm platform
            var exhibitor0 = new GreetingTranslatorApp();
            exhibitor0.Build();
            var vmExhibitor0 = exhibitor0.ViewModel;
            this.Add(vmExhibitor0);
            #endregion
```

And later on it is using it's brand new Render()-method because the 'trade fair' - app does not know anything how to render a GreetingTranslatorApp. Therefore an virtual Render()-method has been added to the ViewModelBase base class whereas the regarding app simply puts its specific implementation to an overridden Render()-method. By the way: "Rendering" means in the scope of classic Windows Forms (without drawing by means of GDI+ based Drawing.dll) operations that dynamically and programmatically desired controls are added to parent collections. The result is a directed graph of nested windows forms controls. For example for now there is a very simple workflow: 

1. GriasdiWinFormApp starts via program.cs the corresponding GriasdiAppContext. GriasdiAppContext starts the GriasdiAppViewModel where subsequently the native Windows Forms Form 'MainView' will be opened on screen. As a standard each native Windows Form Form or UserControl comprises a collection of type Control that can be filled step by step

2. When 'MainView' shows up a native Windows Form Panel - Control that represents the native view of the GreetingTranslatorApp basically is added to the collection of child controls of 'MainView'.

3. Before step 2 took place the module representation - also a panel - of GreetingTranslatorOverview has been populated with some SingleLineEditBox-Controls resp. its native TextBox-representations whereas the filled panel of GreetingTranslatorOverview has been added to the controls of parent GreetingTranslatorApp-panel

As a result basically a nested tree of controls has been 'rendered' to the screen:
           
![griasdi_mvvm_ui_rendering_nested_controls_as_of_20230528_1609](https://github.com/makersdelite/Griasdi/assets/49730186/34eb0d3e-74ee-4d03-a1ce-caa10df9bc3f)
 
GreetingTranslatorOverviewViewModel comprises a Build() and a kind of corresponding Render()-method to provide the specific controls on the one hand and the other hand the 'domain specific' know-how how to render resp. add native child controls to the panel parent control.

```
namespace Griasdi.Apps.GreetingTranslatorApps.MVVMS.VIEWMODELS
{
    public class GreetingTranslatorOverviewViewModel: ViewControlViewModelBase
    {
        public GreetingTranslatorOverviewViewModel() 
        {
        }

        public override void Build()
        {
            var vmInfoPart = new StandardPanelViewModel();
            vmInfoPart.Build();
            this.Add("INFO-PART-PANEL",vmInfoPart);


            var view = vmInfoPart.View as StandardPanelViewControl;
            if (view == null)
            {
                return;
            }
            this.View = view;

            var sleb0 = ViewModelFactory.GetSingleLineEditBox("GREETING-ITALIAN-EDIT-BOX","Ciao");
            vmInfoPart.Add(sleb0);

            var sleb1 = ViewModelFactory.GetSingleLineEditBox("GREETING-BAVARIAN-EDIT-BOX", "Griasdi");
            vmInfoPart.Add(sleb1);

            var sleb2 = ViewModelFactory.GetSingleLineEditBox("GREETING-NORTHERN-DE-HAMBURG-EDIT-BOX", "Moin");
            vmInfoPart.Add(sleb2);

            var sleb3 = ViewModelFactory.GetSingleLineEditBox("GREETING-NORTHERN-DE-HAMBURG-CHATTY-EDIT-BOX", "Moin Moin");
            vmInfoPart.Add(sleb3);
        }

        public override void Render()
        {
            #region method exit strategy
            if (this.Children == null)
            {
                return;
            }


            var vmInfoPart = this.Children["INFO-PART-PANEL"] as ViewModelBase;
            if(vmInfoPart == null)
            {
                return;
            }

            var view = vmInfoPart.View as StandardPanelViewControl;
            if(view==null)
            {
                return;
            }
            var nativeView = view.NativeViewControl as PanelNativeViewControl;
            if(nativeView==null)
            {
                return;
            }
            #endregion
            nativeView.Dock = System.Windows.Forms.DockStyle.None;
            nativeView.BackColor = Color.White;

            var vmTopOffset = 10;
            var vmRunningTop = vmTopOffset;
            foreach (var childVm in vmInfoPart.Children)
            {
                var vm = childVm.Value as ViewControlViewModelBase;
                if (vm == null)
                {
                    continue;
                }

                var vx = vm.View as ViewControlBase;
                var vxNative = vx.NativeViewControl;
                vxNative.SetTop(vmRunningTop);
                vxNative.SetLeft(10);
                vxNative.SetWidth(300);


                if (vm is MultiLineEditBoxViewModel)
                {
                    vxNative.SetHeight(125);
                }
                else
                {
                    if (vm is SingleLineEditBoxViewModel)
                    {
                        vxNative.SetHeight(22);
                    }
                    if (vm is ButtonViewModel)
                    {
                        vxNative.SetHeight(50);
                    }
                }



                nativeView.GetPanel().Controls.Add(vxNative);
                vmRunningTop += vxNative.Height + 5;
            }

        }
    }
}
```

_Info: Unfortunately at the moment there has been a ugly mix of dependencies established to get the spike work: Native Windows Forms references have been set into view model classes resp. objects of type ViewModelBase. This is only for now. Later on - when refactoring takes place - there only will reside custom View and Model references._


***

**As of 2023-05-28 Conceptual: Ok, what if Griasdi-MVVM would be based on an industrial trade fair idea**

It is very appealing to me to start with the City-metaphor at first place to get the whole picture what Griasdi-MVVM is all about but for now I'm going for the industrial trade fair - metaphor because of it's of 'closed' character. Why ? Simply to keep things simple at the moment. Cities are way more flexible and open. I will take this step a bit later.

So, some minutes ago I tried to switch my role from developer to a virtual trade fair exhibitor who has no clue at all how to act as an exhibitor and want's to show his products on a specific fair. Nice try ! To me as an layman regarding industrial trade fairs in common and acting as an exhibitor it's kind a hard to find an appropriate entry point to simply consume pre-configured services like: "I want to be a successful exhibitor on this specific fair. I have no idea how to join your trade fair 'platform'. Please where is the pre-configured workflow process to do that in the right order and in budget like renting a car for a trip". Not so easy !

**What I learned so far:**

If Griasdi-MVVM is acting like an industrial trading fair I have to expose or communicate a kind of standardized and very easy way to help boarding an potential exhibitor or a specific 'app' by e.g. providing an configuration assistant or a step-by-step description to do so. I'm so exited: Do we enter the world of interfaces right now ? I'm afraid so. Just kidding ! Griasdi-MVVM literally calls aloud for precise and well implemented interfaces. "So, you want to enjoy my MVVM services ? Go ahead, simply click on this button and you are ready to go !".  


***

**As of 2023-05-28 Conceptual: Is a real world metaphor out there regarding Griasdi-MVVM to get the whole picture ?**

I'm thinking back and forth regarding a large scale MVVM concept. Who are the main actors of the scene ? Where are they located ? Could one employ human built organizational structures like cities, countries or the at least the entire world. Just kidding ! But to get to my point: What is MVVM resp. Griasdi-MVVM all about ? Is it a library, a framework or simply a hosting container that provides relevant infrastructure to operate properly on a Windows operating system using .NET platform ? So, do we talk about a party methaphor? Do Griasdi-MVVM simply acts as a host and basically provides hospitality and all kind of services to all different guests ? Or does the idea of a grand hotel or an industrial fair fit better into the concept ?

**Party - metaphor**
- main actors: host and guests
- location: universal or individual
- services: food, drinks, dancing, talking
- bring-your-own: food, drinks, personality

**Hotel - metaphor**
- main actors: host and guests
- location: standardized e.g. hotel system chains up to very individual
- services: pre-configured kitchen, restaurants, restaurant for breakfast, restaurant for lunch + dinner, bar, night-club, coiffeur, super-market, room-service, laundry, rent-a-car, rent-a-bike, etc.
- communications: phone, internet
- bring-your-own: -

**Industrial or trade fair - metaphor**
- main actors: operational host, organizing host, exhibitors, visitors
- location: universal, individual
- services: pre-configured like catering, power supply, advertising, employment office, coffee-shops, [etc. (ext.)](https://messe-muenchen.de/en/services/trade-fair-participation/trade-fair-services/service-types/services-on-site.php)  
- communications: phone, mobile phone, internet, WLAN, paper, talking
- mobility: shuttle service
bring-your-own: individual booth or stand concepts are welcome as long specific fair guide lines are met

**City - methaphor**
- main actors: city administration, city dwellers, tourists, others
- location: universal, individual
- services: city hall, news press, schools, universities, train stations, airports, subway, hospitals, sport stadiums, public swimming pools, etc.
- communications: phone, mobile phone, internet, WLAN, paper, talking, pneumatic tubes in rare cases, etc.
- bring-your-own: individual personality, architecture, businesses, etc.
***

I like cherry picking ! What's about taking all the best of each metaphor:

**Griasdi-MVVM - metaphor**
- main actors: operational host, organizing host, exhibitors, visitors, guest
- location: universal, individual
- services: pre-configured base services, news press
- communications: unified messaging system transparent to the actors at the first place
- bring-your-own: do what you want as long your individual appearance and behavior fits into the hosting ecosystem

**As of 2023-05-27 Conceptual: How about implementing large scale apps with Griasdi-MVVM ?**

At this point one have to think about large scale apps that should be implementable using Griasdi-MVVM concept form a scalability perspective. Main question so far: "How could be an "injecting" of any arbitrary business or system app - that needs a scalable ui experience - applied to Griasdi-MVVM ?" like this abstract overview illustrates:

![griasdi_mvvm_ui_wireframe_aggregation_of_related_viewmodels_apps_modules_submodules_directed_graph_as_of_20230527_1605](https://github.com/makersdelite/Griasdi/assets/49730186/2fc0a27a-5ec8-451c-a9c4-81b3465a5ea3)

**Questions to be asked / answered:**

- Overall notification system ?
- Data storage ?
- Automatic IsDirty-Check regarding "There are changes. Do you want to save all changes now ?" when user wants to quit application
- Adding / changing / deleting new apps/ modules / fields 
- etc.


***


**As of 2023-05-27 Conceptual: How about implementing a more structured header-detail-footer layout withd Griasdi-MVVM ?**

From a bird's view perspective a Microsoft Access Form or Word page like "Header-Detail-Footer" - layout pattern would be a generic approach to basically structure MVVM Views resp. ViewModels:

![griasdi_mvvm_ui_wireframe_aggregation_of_related_viewmodels_controls_footer_header_detail_as_of_20230527_1537](https://github.com/makersdelite/Griasdi/assets/49730186/a5286856-6911-4c22-8223-3fe6c70e5af9)

From an implementation standpoint this is basically part of the existing base class GriasdiBase because there is already a kind of 'directed graph' with parent-children - data structure - available, therefore a recursive structure as well.

![griasdi_mvvm_ui_wireframe_aggregation_of_related_viewmodels_controls_footer_header_detail_directed_graph_as_of_20230527_1537](https://github.com/makersdelite/Griasdi/assets/49730186/3f138e18-0270-4841-a087-3db3c61a43af)

This simple method in base class GriasdiBase already - basically - does the trick for later recursive resp. directed graph structures:

```
 public virtual void Add(string keyName, GriasdiBase child)
        {
            #region method exit strategy
            if (keyName == null)
            {
                return;
            }
            if (keyName.Trim().Length == 0)
            {
                return;
            }
            if (child == null)
            {
                return;
            }
            #endregion
            if (this.Children == null)
            {
                this.Children = new Dictionary<string, GriasdiBase>();
            }
            child.Parent = this;
            var keyNameRefined = keyName.Trim().ToUpper();
            #region default settings for name 
            if (child.Name == null)
            {
                child.Name = keyNameRefined;
            }
            if (child.Name != null && child.Name.Trim().Length == 0)
            {
                child.Name = keyNameRefined;
            }
            #endregion
            this.Children.Add(keyNameRefined, child);
        }
```

To visualize this generic "power" a completely different picture could help to get the point:

![SKETCH_CIRCLE_RING_INSET_SOLITAIRE_STRUCTURE_V000A](https://github.com/makersdelite/Griasdi/assets/49730186/70651597-f44f-48a2-a62a-24c3b764822c)

Finally any desired composite object structure can be defined and added to a directed graph - implemented as a .NET dictionary of type ```Dictionary<string, GriasdiBase>``` - if all components or objects are derived from GriasdiBase. Regarding the vizualization one can interpret the platform where the buildings reside on as the dictionary and each building as a special blueprint or class composition of type GriasdiBase as unique children. By the way: The decision rather to go for a dictionary than a List of type GriasdiBase e.g. ```List<GriasdiBase>``` is because of a massive performance boost. Fetching a single item or object from a dictionary by its key is way faster than loop through all items until one will find the desired item. However, this is my humble opinion. 

![griasdi_mvvm_vizualization_of_directed_graph_power_of_griasdibase_parent_children](https://github.com/makersdelite/Griasdi/assets/49730186/b4b67c27-f42c-41e8-9e0e-5afcbe225803)

So, if one wants to store the characterstic elements of a mainstation e.g. the clock of the main station or the building itself with its elements as long the condition "mainstation is derived from GriasdiBase" or "main station clock is derived from GriasdiBase" is met these objects e.g GriasdiMainstation, GriasdiMainstationClock could be added to the directed Graph of type GriasdiBase.

Info: Keep in mind only the corresponding data structure not the vizualization itself. For vizualization one will employ an appropriate rendering 3D or 2D rendering engine that is capable to perform CAD drawings based on matrix calculations. Forementioned [drawings (ext.)](https://app.sketchup.com/share/tc/northAmerica/W8bNz2Cotd4?stoken=f4HVniQPrJZUWGE_MGiV1wi_hXO9tJM8TLTS0y7gWrgu77eeK9uMZwn9MX91FEug&source=web) are [manually (ext.)](https://app.sketchup.com/share/tc/northAmerica/AicEiOlFdpw?stoken=N2W5nJX-ewq__ZjKdU8hpLqLjs3RnIKgel6eclA8h7PCpHPi4uKcOSU2CwMeDE87&source=web) created using [SketchUp (ext.)](https://www.sketchup.com//). 

***

**As of 2023-05-27 to me further efforts regarding architecture and abstraction seem to be appropriate**

Basically and at a first glance the current implementation approaches of Griasdi-MVVM Concept is looking good: There are no more direct Windows Forms references on the scene and adding an EditBox to the UI (=User Interface) is basically dead simple: this.AddButton(name, caption) e.g. this.AddButton("CMD-SHOW-ME-THE-MAGIC", "Show Me The Magic") simply "renders" a Button on the screen resp. actually adds a Windows Forms Button Control to the controls collection of the native "MainView" form. Anyways, an implementer does not need to know anymore how to do this natively using Windows Forms. This specific domain know-how is encapsulated and therefore hidden from the human implementer. 

At least two main aspects are annoying at the moment:

1. "Dumb" adding any Control to the Ui without any useful structuring 

1.1 e.g. aggregating all CRUD - Buttons (CRUD = **C**reate **R**ead **U**pdate **D**elete) into a CRUDBar that manages all CRUD related visualization stuff e.g. enabling and disabling Buttons regarding current state. For example disabling all buttons except the Cancel - button when async saving a record to the storage system.

1.2 e.g. aggregating all related field within an appropriate 'info part' - view model for example expressed or rendered as a native Windows Forms Panel or tab page of a tab control.

![griasdi_mvvm_ui_wireframe_aggregation_of_related_viewmodels_controls_as_of_20230527_1516](https://github.com/makersdelite/Griasdi/assets/49730186/372245bc-fa98-498a-bc9e-e9c9f83c2a14)

_A simple wireframe drawn with Pixel based Microsoft Paint showing basic concepts_


According to the already implemented MVVM 'architecture' a generic approach e.g. AddPanel(name, caption) basically should do the trick:

```
var infoPanel0 = this.AddPanel("INFO-PANEL-0","Translation phrases:");
infoPanel0.AddSingleLineButton("Griasdi");
infoPanel0.AddSingleLineButton("Hi");

...

var crudBar = this.AddPanel("CRUD-BAR","");
crudBar.AddButton("Save");
crudBar.AddButton("Edit");

```


2. The current distinct or discrete event handling when a user clicks on a Windows Forms Button the event is abstracted away upstream but still too specific. Should a ViewModel propagate discrete events like ViewModelClicked at all ? Or would it be more appropriate to do a further abstraction and simply provide some sort of 'notification' like in the 'official' MVVM pattern when ['property change notification' (ext.)](https://learn.microsoft.com/en-us/dotnet/desktop/wpf/data/how-to-implement-property-change-notification?view=netframeworkdesktop-4.8) comes into play.


***


**As of 2023-05-27 still playing around with some small refactory approaches regarding ViewModelFactory**

![griasdi_mvvm_ui_with_multi_line_edit_box_as_of_20230527_1321](https://github.com/makersdelite/Griasdi/assets/49730186/9261c6c7-31a9-48a2-835a-4d4d69b43c4d)

To further hide complexity from an implementer one could provide "in-line" Add - Methods that are obviously available on demand like this approach:

```
 var sleb4 = this.AddSingleLineEditBox("GREETING-GREEK-EDIT-BOX", "yasou");
 var sleb5 = this.AddMultiLineEditBox("GREETING-GREEK-INFO-EDIT-BOX", "yasou or short ya! is the greek way to say 'hi'");

 var sb6 = this.AddButton("EDIT-BUTTON", "Edit");
 sb6.ViewModelClicked += ButtonViewModelClicked;

```
  
```
 public EditBoxViewModel AddSingleLineEditBox(string name, string caption)
        {
            EditBoxViewModel retVal = null;
            var vm = ViewModelFactory.GetSingleLineEditBox(name, caption);
            this.Add(vm);
            retVal = vm;
            return retVal;
        }
        public EditBoxViewModel AddMultiLineEditBox(string name, string caption)
        {
            EditBoxViewModel retVal = null;
            var vm = ViewModelFactory.GetMultiLineEditBox(name, caption);
            this.Add(vm);
            retVal = vm;
            return retVal;
        }


        public ButtonViewModel AddButton(string name, string caption)
        {
            ButtonViewModel retVal = null;
            var vm = ViewModelFactory.GetButton(name, caption);
            this.Add(vm);
            retVal = vm;
            return retVal;
        }
```



**As of 2023-05-27 playing around with some small refactory approaches regarding ViewModelFactory**

At the moment - a bit annoying - there is still to much to know. Especially the distinct hard wired event handling looks not generic at all. It does work but looks a bit ugly especially when it comes to a bunch of switch cases for save, new, cancel, edit, print, settings, etc. Additionally an implementer has to know that view models like button or edit boxes have to be added to a view model dictionary.


```
            var sb4 = ViewModelFactory.GetButton("New");
            sb4.ViewModelClicked += ButtonViewModelClicked;
            this.Add(sb4);

            var sb5 = ViewModelFactory.GetButton("SAVE-BUTTON", "Save");
            sb5.ViewModelClicked += ButtonViewModelClicked;
            this.Add(sb5);
            #endregion
```

**As of 2023-05-27 a small enhancement has been developed: a StandardButtonViewModel with subsequent classes for corresponding view controls resp. native view controls using a Windows Forms Button.**

![griasdi_mvvm_ui_with_button_vm_as_of_20230527_0858](https://github.com/makersdelite/Griasdi/assets/49730186/e4765b83-b685-4a91-bdf3-aec01176f57b)

A very simple - hard wired - factory provides ready-to-go objects freshly created based on their distinct blueprints resp. class definitions. I'm sure this isn't IoC (= Inversion of Control) at all but a nice try not to create instances always using the 'new' keyword. Anyways, the consuming code does not know - and has not to know - any implementation details, but only has to know which distinct key name has to be provided to the ViewModelFactory.Get(keyName) method. ViewModelFactory itself is implemented as a so called static class. Therefore only on single object of this type does reside in memory. It seems to be a [common (ext.)](https://stackoverflow.com/questions/16394724/factory-pattern-in-c-sharp) practice to do so. 

```
namespace Griasdi.Mvvms.ViewModels.Factories
{
    public static class ViewModelFactory
    {
        public static ViewModelBase Get(string name)
        {
            ViewModelBase retVal = null;
            #region method exit strategy
            if (name == null)
            {
                return retVal;
            }
            if(name.Length == 0)
            {
                return retVal;
            }
            #endregion
            var nameRefined = name.Trim().ToUpper();
            switch (nameRefined)
            {
                case "SINGLE-LINE-EDIT-BOX":
                    retVal = new SingleLineEditBoxViewModel();
                    break;
                case "MULTI-LINE-EDIT-BOX":
                    retVal = new MultiLineEditBoxViewModel();
                    break;
                case "STANDARD-BUTTON":
                    retVal = new StandardButtonViewModel();
                    break;
                default:
                    break;
            }
            retVal.Build();
            return retVal;
        }
    }
}
```

Using this hand made factory implementation within the consuming code basically is straight forward:

```
            var sb2 = ViewModelFactory.Get("STANDARD-BUTTON") as ButtonViewModel;
            sb2.SetValue("Settings");
            sb2.ViewModelClicked += Sb0_ViewModelClicked;
            this.Add("SETTINGS-BUTTON",sb2);
            #endregion
```

However a human implementer - therefore no automatic ui builder engine - must still know to much: specific lookup key e.g. "STANDARD-BUTTON" and several properties and methods to set appropriately e.g. name, caption and call back method when a button has been clicked by a user later on. Therefore some simplification could be a good move employing a kind of refactoring like this conceptual idea:

```
var sb2 = ViewModelFactory.GetButtonDefault("Settings", PleaseCallThisMethodwhenClickedByUser);
```
or a more generic approach:

```
var sb2 = GriasdiHelper.GetButton("Settings",PleaseCallThisMethodwhenClickedByUser)
```


**As of 2023-05-25 a very simple MVVM framework has been implemented comprising an application main view and an app exit validation message box when a user accidentally clicks on [x]-button of view header area:**

![image](https://github.com/makersdelite/Griasdi/assets/49730186/56a7a8f3-9790-4840-ae18-c74519184a3c)

This is my conceptual idea of a MVVM based windows forms app, that does not reflect the "official" way at all:

- a form does not consist of any custom code behind except automatically generated one by Visual Studio
- a form reference is stored in a custom view object that is defined in a ViewBase class
- the reference of the custom view object is stored in a custom view model object that is defined in a ViewModelBase class
- the startup project has been created at first place using a default windows forms project template within Visual Studio and modified afterwards as follows:
  1. Introducing a custom Application Context Class GriasdiAppContext that derives from ApplicationContext
  2. Replacing Application.Run(MainView()) with Application.Run(appContext) within Program.cs therefore removing the direct coupling to a form object
  3. Enrich forementioned ViewBase and ViewModelBase classes with corresponding event handlers that mimic the windows form closed and closing event concept in an custom but abstract manner
  4. Bundle up all measurements especially windows form initiated event handling within GriasdiAppContext of startup project GriasdiWinFormApp e.g. avoid quitting application if a user accidentally clicks on [x] - button of main application window

By the way: When it comes to employ a kind of "wrapper" or "decorator" pattern that encapsulates a native windows forms object in custom abstracted objects like view resp. view model it is kind a weired to mimic a corresponding e.Cancel = true setting on form closing because custom ViewBase resp. ViewModelBase had no similiar Cancel concept at the first place. Because of this custom GriasdiViewEventArgs and GriasdiViewModelEventArgs classes that consist of a Cancel method derived from GriasdiEventArgs have been introduced. When ever a windows form closed or closing event fires up a custom but abstract GriasdiViewEventArg object will be created and populated with the native Windows forms event arguments e.g. FormClosingEventArgs that derives from CancelEventArgs. The custom GriasdiEventArgs then bubbles upwards to their consuming and corrsponding event handlers. So, if a user clicks on No-button of the decision message box "Do you really want to close the application ?" a simple Cancel() - method resp. the corresponding distinct implementation will be called: Cancel()-method of the custom view event args object and finally setting Cancel=true of the stored FormClosingEventArgs - object.   

**Griasdi-MVVM avoids Windows Forms references at first place at all costs. Therefore the characteristic program.cs file rather "runs" an AppContext than a Form object.**

```
namespace GriasdiWinFormApp
{
    internal static class Program
    {
        /// <summary>
        /// The main entry point for the application.
        /// </summary>
        [STAThread]
        static void Main()
        {
            Application.EnableVisualStyles();
            Application.SetCompatibleTextRenderingDefault(false);
            var appContext = new GriasdiAppContext();
            appContext.Build();
            appContext.Perform();
            Application.Run(appContext);
           
        }
    }
}
```
Info: At the moment I explicitly do employ a Build()-method after instantiating a custom object and sometimes also perform() "something". So, guess I have to refactor these kind of stuff later on.

**event handler within GriasdiAppContext that tries to detect a triggered closing event of the application main view model that obviously is "connected" to the Windows Forms based MainView resp. Form spitting out FormClosingEventArgs.**

```
        namespace GriasdiWinFormApp
{
    //source: https://learn.microsoft.com/en-us/dotnet/api/system.windows.forms.applicationcontext?view=windowsdesktop-7.0
    public class GriasdiAppContext: ApplicationContext
    {
        public ViewViewModelBase ViewModel { get; set; }

        public GriasdiAppContext()
        {
        }

        public virtual void RegisterEvents()
        {
            Application.ApplicationExit += Application_ApplicationExit;
            this.ViewModel.Closed += ViewModel_Closed;
            this.ViewModel.Closing += ViewModel_Closing;
        }

        #region event handler
        private void ViewModel_Closing(object sender, GriasdiEventArgs e)
        {
            //source: https://stackoverflow.com/questions/12409529/how-to-prevent-or-block-closing-a-winforms-window
            var ea = e as GriasdiViewModelEventArgs;
            if(ea == null)
            {
                return;
            }
            var window = MessageBox.Show("Do you really want to quit application ?", "Decision", MessageBoxButtons.YesNo);
            if(window == DialogResult.No)
            {
                ea.Cancel();
            }
        }

        private void ViewModel_Closed(object sender, GriasdiEventArgs e)
        {
            Application.Exit();
        }
        #endregion

        public virtual void Build()
        {
            

            var vm = new GriasdiAppMainViewModel();
            vm.Build();
            this.ViewModel = vm;

            this.RegisterEvents();
        }

        #region event handler
        private void Application_ApplicationExit(object sender, EventArgs e)
        {
            //tbd
        }
        #endregion

        public void Perform()
        {
            if(this.ViewModel == null)
            {
                return;
            }
            this.ViewModel.Show();
        }
    }
}

```

**defining a very first custom EventArgs Class resp. object that is capable to temporarily store a native FormClosingEventArgs object**

```
namespace Griasdi.Events
{
    public class GriasdiViewModelEventArgs:GriasdiEventArgs
    {
        public GriasdiViewModelEventArgs() 
        {
        }
        public virtual void Cancel()
        {
            foreach (var eventArg in this.EventArgsDictionary)
            {
                var viewEventArg = eventArg.Value as GriasdiViewEventArgs;
                if(viewEventArg == null)
                {
                    continue;
                }
                viewEventArg.Cancel();
            }
        }
    }
}

```

**defining how to add native - or any EventArgs derived types - to an event args dictionary for later use**

```
namespace Griasdi.Events
{
    public class GriasdiEventArgs:EventArgs
    {
        public Dictionary<string,EventArgs> EventArgsDictionary { get; set; }

        public GriasdiEventArgs() 
        {
        }

        public void Add(string key,EventArgs e)
        {
            if(this.EventArgsDictionary==null)
            {
                this.EventArgsDictionary=new Dictionary<string,EventArgs>();
            }
            this.EventArgsDictionary.Add(key, e);
        }

    }
}
```

**defining the view - not the view control - related view model base class that - among other things - tries to handle resp. manage underlying native events e.g. FormClosing or FormClosed**

```
namespace Griasdi.Mvvms.ViewModels
{
    public class ViewViewModelBase:ViewModelBase
    {
        #region event section
        #region close
        public event EventHandler<GriasdiEventArgs> Closed;
        public void OnClosed(GriasdiEventArgs e)
        {
            EventHandler<GriasdiEventArgs> handler = Closed;
            if (handler != null)
            {
                handler(this, e);
            }
        }
        public void RaiseCloseEvent(EventArgs e)
        {
            var ea = new GriasdiViewModelEventArgs();
            ea.Add("CLOSED-EVENT-ARGS", e);
            this.OnClosed(ea);
        }
        #endregion

        #region closing
        public event EventHandler<GriasdiEventArgs> Closing;
        public void OnClosing(GriasdiEventArgs e)
        {
            EventHandler<GriasdiEventArgs> handler = Closing;
            if (handler != null)
            {
                handler(this, e);
            }
        }
        public void RaiseClosingEvent(EventArgs e)
        {
            var ea = new GriasdiViewModelEventArgs();
            ea.Add("CLOSED-EVENT-ARGS", e);
            this.OnClosing(ea);
        }
        #endregion


        #endregion

        public ViewViewModelBase()
        {
        }
        
        public override void RegisterEvents() 
        {
            var view = this.View as ViewBase;
            if(view == null)
            {
                return;
            }
            view.Closed += View_Closed;
            view.Closing += View_Closing;
        }

        private void View_Closing(object sender, GriasdiEventArgs e)
        {
            this.RaiseClosingEvent(e);
        }

        private void View_Closed(object sender, GriasdiEventArgs e)
        {
            this.RaiseCloseEvent(e);
        }

        public override void Show()
        {
            var view = this.View as ViewBase;
            if (view == null)
            {
                return;
            }
            view.Show();
        }
    }
}
```

**ViewModelBase based view models store a corresponding view object of type ViewBase that - employing a kind of decorator pattern - itself stores a reference to a native Windows Form form object and connects to native events like FormClosing in an encapsulated manner.**

```
namespace Griasdi.Mvvms.Views
{
    public class ViewBase:GriasdiBase
    {
        #region event section
        #region close
        public event EventHandler<GriasdiEventArgs> Closed;
        public void OnClosed(GriasdiEventArgs e)
        {
            EventHandler<GriasdiEventArgs> handler = Closed;
            if (handler != null)
            {
                handler(this, e);
            }
        }
        public void RaiseCloseEvent(EventArgs e)
        {
            var ea = new GriasdiViewEventArgs();
            ea.Add("CLOSED-EVENT-ARGS", e);
            this.OnClosed(ea);
        }
        #endregion
        #region closing
        public event EventHandler<GriasdiEventArgs> Closing;
        public void OnClosing(GriasdiEventArgs e)
        {
            EventHandler<GriasdiEventArgs> handler = Closing;
            if (handler != null)
            {
                handler(this, e);
            }
        }
        public void RaiseClosingEvent(EventArgs e)
        {
            var ea = new GriasdiViewEventArgs();
            ea.Add("CLOSING-EVENT-ARGS",e);
            this.OnClosing(ea);
        }
        #endregion
        #endregion



        public NativeViewBase NativeView{ get; set; }

        public virtual void SetView(NativeViewBase nativeView)
        {
            this.NativeView = nativeView;

            if(this.NativeView == null)
            {
                return;
            }
            this.RegisterEvents();
        }

        public override void RegisterEvents()
        {
            this.NativeView.FormClosed += View_FormClosed;
            this.NativeView.FormClosing += View_FormClosing;
        }

        private void View_FormClosing(object sender, FormClosingEventArgs e)
        {
            this.RaiseClosingEvent(e);
        }

        private void View_FormClosed(object sender, FormClosedEventArgs e)
        {
            this.RaiseCloseEvent(e);
        }

        public virtual void Show()
        {
            #region method exit strategy
            if (this.NativeView == null)
            {
                return;
            }
            #endregion
            this.NativeView.Show();
        }
        public virtual void Close()
        {
            #region method exit strategy
            if (this.NativeView == null)
            {
                return;
            }
            #endregion
            this.NativeView.Close();
        }
    }
}

```

**this is the place where a distinct native windows form object meets the corresponding or "wrapping" MVVM View:**

```
namespace GriasdiWinFormApp.MVVMS.VIEWS
{
    public class GriasdiAppMainView:ViewBase
    {
        public GriasdiAppMainView() 
        {
        }

        public override void Build()
        {
            var winView = new MainView();
            winView.Text = "GriasdiAppMainView";
            winView.WindowState = FormWindowState.Maximized;
            this.SetView(winView);
        }
    }
}
```

**MainView itself derives from NativeViewBase**

```
namespace GriasdiWinFormApp.MVVMS.VIEWS.NATIVEVIEWS
{
    public partial class MainView : NativeViewBase
    {
        public MainView()
        {
            InitializeComponent();
        }
    }
}
```

**NativeViewBase simply derives from Windows Form and - cosmetically - "replaces" the wording form with native view**

```
namespace Griasdi.Mvvms.Views.NativeViews
{
    public partial class NativeViewBase : Form
    {
        public NativeViewBase()
        {
            InitializeComponent();
        }
    }
}
```

**Finally GriasdiBase defines the common denominator for all subsequent custom classes. As a very base class it provides basic services like ability to store child items in a dictionary and some common virtual methods that can be overridden with specific implementatins by deriving custom classes e.g. Build() or RegisterEvents()**

```
namespace Griasdi.Commons
{
    public class GriasdiBase
    {
        #region properties
        public string Uid { get; set; }
        public string Name { get; set; }
        public string Description { get; set; }
        public GriasdiBase Parent { get; set; }
        public Dictionary<string, GriasdiBase> Children { get; set; }
        #endregion

        public GriasdiBase()
        {
            this.Uid = StringHelper.GetGuid();
        }

        public virtual void RegisterEvents()
        {
        }

        public virtual void Build()
        {

        }

        public virtual void Add(GriasdiBase child)
        {
            if (child == null)
            {
                return;
            }

            if (this.Children == null)
            {
                this.Children = new Dictionary<string, GriasdiBase>();
            }

            child.Parent = this;
            this.Children.Add(child.Uid, child);
        }

        public virtual void Add(string keyName, GriasdiBase child)
        {
            #region method exit strategy
            if (keyName == null)
            {
                return;
            }
            if (keyName.Trim().Length == 0)
            {
                return;
            }

            if (child == null)
            {
                return;
            }
            #endregion

            if (this.Children == null)
            {
                this.Children = new Dictionary<string, GriasdiBase>();
            }
            child.Parent = this;
            var keyNameRefined = keyName.Trim().ToUpper();
            this.Children.Add(keyNameRefined, child);
        }
        public virtual GriasdiBase Clone()
        {
            return null;
        }
    }
}

```


***

As of 2023-05-26 a simple spike has been created so far demonstrating basic usage of Griasdi-MVVM Concept.


![griasdi_mvvm_ui_as_of_20230526_1313](https://github.com/makersdelite/Griasdi/assets/49730186/99c8413b-eacd-4d24-95ac-b7bfce9c5d6a)


**add some single line edit boxes (sleb's) to a view model dictionary:**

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
***

**2023-05-26: Introducing multi line edit box view model by toggling the MultiLine property of underlying native TextBox Control**

![griasdi_mvvm_ui_with_multi_line_edit_box_as_of_20230526_1710](https://github.com/makersdelite/Griasdi/assets/49730186/21cc6ba0-7358-44b5-b0d8-cd4ac9e446b8)

MultiLineEditBoxViewModel and SingleLineEditBoxViewModel derive from EditBoxViewModel resp. encapsulated base class EditBoxNativeViewControl. Therefore a new method SetMultiline(bool value) has been introduced and some necessary methods SetTop, SetHeight, SetLeft, SetLeft to adjust the actual presentation on the underlying form depending on single or multiline appearance.

```
public partial class EditBoxNativeViewControl : EditNativeViewControlBase
    {

        #region event section
        #region close
        public event EventHandler<GriasdiEventArgs> ValueChanged;
        public void OnValueChanged(GriasdiEventArgs e)
        {
            EventHandler<GriasdiEventArgs> handler = ValueChanged;
            if (handler != null)
            {
                handler(this, e);
            }
        }
        public void RaiseValueChangeEvent(EventArgs e)
        {
            var ea = new GriasdiViewEventArgs();
            ea.Add("VALUE-CHANGED-EVENT-ARGS", e);
            this.OnValueChanged(ea);
        }
        #endregion
        #endregion

        public EditBoxNativeViewControl()
        {
            InitializeComponent();
        }

        public override void Build()
        {
            this.RegisterEvents();
        }

        public override void RegisterEvents()
        {
            var tbx = this.TextBox;
            if(tbx == null)
            {
                return;
            }
            tbx.TextChanged += Tbx_TextChanged;
        }

        #region event handler
        private void Tbx_TextChanged(object sender, EventArgs e)
        {
            this.RaiseValueChangeEvent(e);
        }
        #endregion

        public Control GetTextBox()
        {
            return this.TextBox;
        }
        public void SetValue(string value)
        {
            this.TextBox.Text = value;
        }
        public string GetValue()
        {
            return this.TextBox.Text;
        }

        public virtual void SetMultiline(bool value)
        {
            var tb = this.TextBox;
            tb.Multiline = value;

            tb.ScrollBars = ScrollBars.Vertical;
            tb.AcceptsReturn = true;
            tb.AcceptsTab = true;
            tb.WordWrap = true;
        }

        public override void SetHeight(int value)
        {
            base.SetHeight(value);
            this.TextBox.Height = value;
        }
        public override void SetTop(int value)
        {
            base.SetTop(value);
            this.TextBox.Top = 0;
        }

        public override void SetWidth(int value)
        {
            base.SetWidth(value);
            this.TextBox.Width = value;
        }
    }
}

```
ToDo: Refactoring of some methods e.g. SetLeft(int value) missing

**A "specialized" native View Class that derives from EditBoxNativeViewControl simply calls the forementioned SetMultiline() method:**

```
namespace Griasdi.Mvvms.Views.NativeViews.EditViewControls
{
    public partial class MultiLineEditBoxNativeViewControl : EditBoxNativeViewControl
    {
        public MultiLineEditBoxNativeViewControl()
        {
            InitializeComponent();
        }

        public override void Build()
        {
            base.SetMultiline(true);
        }
    }
}
```

At the moment the corresponding base class EditNativeViewControlBase resp. NativeViewControlBase that simply derives from native Windows Forms UserControls defines the virtual stub methods looks like this:

```
namespace Griasdi.Mvvms.Views.NativeViews
{
    public partial class NativeViewControlBase : UserControl
    {
        public NativeViewControlBase()
        {
            InitializeComponent();
        }

        public virtual void Build()
        {
        }

        public virtual void RegisterEvents()
        {
        }

        public virtual void SetHeight(int value)
        {
            this.Height = value;
        }
        public virtual void SetWidth(int value)
        {
            this.Width = value;
        }
        public virtual void SetTop(int value) 
        {
            this.Top = value;
        }
        public virtual void SetLeft(int value) 
        {
            this.Left = value;
        }
    }
}

``` 
