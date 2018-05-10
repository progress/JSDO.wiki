**Angular Version:** 5.2.0  
**JSDO Version:** 5.0.0

### Setup
* npm -g install @angular/cli@1.6.5
* ng new jsdo-angular
* cd jsdo-angular
* npm install @progress/jsdo-angular
* ng serve

See https://cli.angular.io for info on Angular CLI.

### Code for app.component.css
~~~
li:focus {
    background: lightgreen;
}

.active {
    background-color: lightgreen;
}
~~~

### Code for app.component.html
~~~
<h2>{{title}}</h2>

<div>
    <div>
        <button (click)="newItem()">New</button>
        <button (click)="saveItem()">Save</button>
        <button (click)="deleteItem()">Delete</button>
    </div>
    <div style="background-color: lightcoral;">{{appMessage}}</div>
    <div style="width: 300px; float: left;">
        <ul style="list-style-type:none;">
            <li *ngFor="let item of items; let i = index" 
                [class.active]="isSelected(i)" 
                [attr.data-index]="i" 
                tabindex="1" (click)="selectItem(i)">{{item.Name}}</li>
        </ul>
    </div>
    <div style="margin-left: 300px;">
        <div style="width: 50%; padding: 10px;">
            <label>CustNum</label>
            <input [value]="customer.CustNum" disabled="false" />
        </div>
        <div style="width: 50%; padding: 10px;">
            <label>Name</label>
            <input [value]="customer.Name" (input)="customer.Name = $event.target.value" />
        </div>
        <div style="width: 50%; padding: 10px;">
            <label>State</label>
            <input [value]="customer.State" (input)="customer.State = $event.target.value" />
        </div>
        <div style="width: 50%; padding: 10px;">
                <label>Balance</label>
                <input [value]="customer.Balance" (input)="customer.Balance = $event.target.value" />
            </div>        
    </div>
    <div style="clear: both;"></div>
</div>
~~~

### Code for app.component.ts
~~~
import { progress } from '@progress/jsdo-core';
import {
    DataResult,
    DataSource,
    DataSourceOptions } from '@progress/jsdo-angular';

const serviceURI = 'https://oemobiledemo.progress.com/OEMobileDemoServices';
const catalogURI = 'https://oemobiledemo.progress.com/OEMobileDemoServices/static/SportsService.json';

export class CustomerService {
    private dataSource: DataSource;

    createSession(callback) {
        progress.data.getSession({
            serviceURI,
            catalogURI,
            authenticationModel: 'anonymous'
        }).then(() => {
            this.dataSource = new DataSource({
                jsdo: new progress.data.JSDO({
                    name: 'Customer'
                })
            });
            this.readCustomers(callback);
        }, () => {
            console.log('Error while creating session.');
        });
    }

    readCustomers(callback) {
        this.dataSource.read({
            filter: {
                field: 'State',
                operator: 'eq',
                value: 'HI'
            }
        }).subscribe((myData: DataResult) => {
            callback(myData.data);
        });
    }
}

~~~


