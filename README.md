Total Items
CountRows('Inventory Items')

Low StockItems
CountRows(
    Filter('Inventory Items', Quantity < 40)
)

Total Stock value
Sum(
    'Inventory Items',
    Quantity * UnitPrice
)

Total Suppliers
"Suppliers: " & CountRows(Suppliers)

Save code

SubmitForm(Form1);
Notify("Category Saved Successfully", NotificationType.Success);
Navigate('Category Screen')

Search code
Search(
    Text file name,
    txtSearchbox.Value,
    Title
)

Delete code 

ClearCollect(vardeletitem, ThisItem);

ForAll(
    vardeletitem,
    Patch(
        'Deleted Suppliers Screen_1',
        Defaults('Deleted Suppliers Screen_1'),
        {
            Title: Title15_Suppliers.Text,
            Phone: LBL_Phone.Text,
            Email: ThisItem.Email,
            Address:ThisItem. Address,
            GST: GST
        }
    )
);

Remove(Suppliers, First(vardeletitem));

Search code with Dropdown
 If(
    Dropdown1.Selected.Value="All",
    'Inventory Items',
Filter(
    'Inventory Items',
    Category.Value = Dropdown1.Selected.Value
    )
),'Searchbox Inventory'.Text,
Title

Low Stock Alert Code
Filter(
   'Inventory Items',
    Value(Quantity) <=Value(ReorderLevel)
)

Warning Symbol code
ThisItem.Quantity <= ThisItem.ReorderLevel

Pie Chart code
PieChart1.SeriesLabels



Recovey code 

ClearCollect(varrecoveryitem,ThisItem);ForAll(
    varrecoveryitem,
    Patch(
        'Suppliers',
        Defaults('Suppliers'),
        {
            Title:ThisItem.Title,
            Phone:ThisItem.Phone,
            Email:ThisItem.Email,
            Address:ThisItem.Address,
            GST:ThisItem.GST
        }
    )
);Remove('Deleted Suppliers Screen_1',ThisItem)



