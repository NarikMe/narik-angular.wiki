# UI Inheritance

One of the major features of Narik is UI inheritance. As you can inherit from a component ts class, you can inherit from a base HTML file in a component template. It's completely different from the content projection. In UI inheritance, unlike content projection, no need to have two different components, actually all part of the created UI(UI created after apply inheritance) has one ts file.

Whit this feature you can create multiple components with one HTML UI.

## How you should do that

1. **Create Templates**
  
    First of all you should define your templates. a template is a html file like other html file inside your application. it contains html tag, you're angular component's tag, directives and ....  
    But also it can contains **narik-section**.
    **narik-section** specify places that can be customized by views use this template.

    for example :  

    This is default Narik template for detail(Edit) forms:

    ```html
    <narik-busy-indicator>
    <narik-mat-toolbar toolbarKey="{{config && config.toolbarKey ? config.toolbarKey : 'detailToolBar'}}"> </narik-mat-toolbar>
    <mat-card>
        <form
        #form="ngForm"
        novalidate
        name="frmDetail"
        >
        <div narik-section="formContent"></div>
        </form>
    </mat-card>
    </narik-busy-indicator>
    ```

    Every view that want to use this template, can only change **narik-section** sections.  
    Each view can has multiple **narik-section** with different names.

    You can have multiple templates and put them wherever you  want inside your application structure.

2. **Config Template Resolver**

    After You define templates, you should specify how they used. For this you should define a
    **TemplateResolver** class. this class must has a **Resolve** method that receives an **key** and returns template information.  
    TemplateResolver Example:

    ```javascript
        class TemplateResolver {
            Resolve(key) {
                switch (key) {
                    case "NarikListUi":
                        return {
                            template: "",
                            templateUrl: "./app/templates/list-template.html"
                        };
                    case "NarikDetailUi":
                        return {
                            template: "",
                            templateUrl: "./app/templates/detail-template.html"
                        };
                    case "WidgetDesignUi":
                        return {
                            template: "",
                            templateUrl: "./app/templates/widget-design-template.html"
                        };
                    default:
                        break;
                    }
            }
        }
    ```

    This sample says that if some view request "NarikListUi" template, "./app/templates/list-template.html" will be returned.

    **Resolve** method output, is an object with two fields:
    template and templateUrl.

    If template field has value, it will be used, otherwise templateUrl will be used.
    Maybe you use **template** when your template is small and you don't want create a html file for that.

    After you define **TemplateResolver** class you must introduce it to webpack.

    To do this, change  **extra-webpack.config.js** like this:

    ```javascript
    var NarikCompilerPlugin = require("narik-webpack-tools/narik-compiler-plugin");
    var TemplateResolver = require("./build-tools/template-resolver");

    module.exports = {
        module: {
            rules: [
            {
                test: /\.tsx?$/,
                use: [
                {
                    loader: "narik-webpack-tools",
                    options: {
                        resolver: new TemplateResolver()
                    }
                }
                ]
            }
            ]
        },
        plugins: [
            new NarikCompilerPlugin({
                decoratorPattern: new RegExp(/Ui$/),
                resolver: new TemplateResolver({})
            })
        ]
    };
    ```

3. **Use Template**
  
   To use templates, Narik provides you one decorator, **@NarikBaseTemplate**.

   See this example:

   ```typescript
    import { NarikBaseTemplate } from "narik-core";
    import { NarikUiDetailForm } from "narik-ui-material";

    import { Component, Injector } from "@angular/core";

    @NarikBaseTemplate("NarikDetailUi")
    @Component({
        templateUrl: "event-type-detail.component.html"
    })
    export class EventTypeDetailComponent extends NarikUiDetailForm<any> {
        static readonly COMPONENT_NAME = "EventTypeDetailComponent";

        constructor(injector: Injector) {
            super(injector);
        }
    }

   ```

    In this example **EventTypeDetailComponent** uses "**NarikDetailUi**" as template for it's view.

    And  **"event-type-detail.component.html"** is like this:

    ```html
    <ng-template #formContent>
        <narik-dynamic-form [model]="currentEntity" [fields]="fields"></narik-dynamic-form>
        <narik-color-input cpPosition='left' label="{{'color' | translate}}" [itemClass]="'color-picker'" [(ngModel)]="currentEntity.color"></narik-color-input>
    </ng-template>

    ```

    If you don't want to make any changes  in template, you're component will be like this:

    ```typescript
    import { NarikBaseTemplate } from "narik-core";
    import { NarikUiListForm } from "narik-ui-set";
    import { Component, Injector } from "@angular/core";

    @NarikBaseTemplate("NarikListUi")
    @Component({
        template: ""
    })
    export class GeneralListComponent extends NarikUiListForm<any> {
        static readonly COMPONENT_NAME = "GeneralListComponent";
        constructor(injector: Injector) {
            super(injector);
        }
    }

    ```

4. **Define Custom Template Decorators (This section is optional)**  

   Many times you have a lot of views that use templates, so the probability of error in Template key writing  is high. To prevent this problem you can create your custom decorators.

   for example this sample shows the decorator for "**NarikListUi**":

   ```typescript
    import { TypeDecorator } from "@angular/core";
    import { applyBaseTemplate } from "narik-core";

    export function NarikListUi() {
        const typeDecorator: TypeDecorator = <TypeDecorator>(
            function TypeDecorator(cls: any) {
            return applyBaseTemplate(cls, "NarikListUi");
            }
        );
        return typeDecorator;
    }
   ```

   So the previous sample can be changed:

   ```typescript
    import { NarikUiListForm } from "narik-ui-set";
    import { Component, Injector } from "@angular/core";
    import { NarikListUi } from "../template-decorators/template.decorator";

    @NarikListUi()
    @Component({
        template: ""
    })
    export class GeneralListComponent extends NarikUiListForm<any> {
        static readonly COMPONENT_NAME = "GeneralListComponent";
        constructor(injector: Injector) {
            super(injector);
        }
    }

    ```

***
> <span style="color:red"> **Be careful** </span> : **The process of creating view from base templates takes place at build time, not runtime**.
***

## You can see more complete example in these narik samples and starters

[narik-material-starter](https://github.com/NarikMe/narik-material-starter)  
[narik-material-demo](https://github.com/NarikMe/narik-material-demo)  
[narik-devextreme-demo](https://github.com/NarikMe/narik-devextreme-demo)  
[narik-devextreme-starter](https://github.com/NarikMe/narik-devextreme-starter)  
