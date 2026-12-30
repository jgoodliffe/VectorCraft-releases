# Records

[← Guide](README.md)

Records let objects carry your own data beside their shape: an asset number, a supplier,
a hire rate, an inspection date. Worksheets, reports, data tags and Data Visualization can
all read them.

## Make a record format

A **record format** is a named list of fields. Record formats are resources of the file and
are listed in the **Resource Manager** under **Record Formats**.

1. Choose **Tools ▸ Records ▸ New Record Format…**, or click **New Record Format…** in the
   Resource Manager. The **Record Format** editor opens with one text field.
2. Type a **Name**. It must differ from the names of the other formats.
3. For each field, type its name and choose its **Type**. Set a **Default** if you want one.
4. Click **Add Field** for more fields. Use ↑ and ↓ to reorder them, and **Remove** to take
   one out.
5. Click **OK**.

![The Record Format editor with the sample's Rigging Hire format](../images/records-format.png)

| Type | Holds | When you type a value |
|---|---|---|
| Text | Any text | Kept as typed |
| Integer | A whole number | Rounded to a whole number |
| Number | A number | Must read as a number |
| Dimension | A length | Read in the document's units and shown in them |
| Boolean | Yes or no | A checkbox. You can also type yes/no, true/false, y/n, 1/0 or on/off |
| Pop-up | One of a list of choices | Type the choices one per line, then pick the default (or **No default**) |
| Date | A date | Type `2026-12-10`, `10/12/2026` (day first), `10 Dec 2026` or `Dec 10 2026`. Stored and shown as `2026-12-10` |

For Number and Integer fields, tick **Format** to show values with set **Decimals**,
**1,000s** separators, and text **Before** and **After** the number (`£1,250.00`,
`12.5 kg`). The stored value doesn't change.

An object with no value of its own for a field shows the field's default.

To change a format later, click its name in the Resource Manager. The list also has
**Duplicate** and **Delete** for each format. Deleting a format detaches it from every
object. Removing a field removes its values from every object. Undo brings both back.

## Attach records and fill them in

1. Select one or more objects.
2. In the **Object Info** palette, open the **Data** tab.
3. Tick a record format to attach it. Untick it to remove it.
4. Fill in the fields. Each value is checked against the field's type when you commit it.
   A value that doesn't fit is refused, and the status line says why.

With several objects selected:

- a format attached to only some of them shows as "(on 2 of 5)". Tick it to attach it to
  all of them;
- a field shows its value when every object agrees, and is blank or "(mixed)" when they
  differ;
- an edit sets the value on every selected object.

You can also use the Tools menu:

- **Tools ▸ Records ▸ Attach Record…** attaches a format to the selected objects. Click the
  format's name in the window.
- **Tools ▸ Records ▸ Detach Records** removes every record from the selected objects.

### Records on symbols

Select a symbol in the Resource Manager and tick formats under **Records on new instances**.
Each new instance of the symbol then gets those records. Instances already in the drawing
don't change.

## The Data Manager

**Tools ▸ Data Manager…** lists each kind of object in the drawing, how many there are,
and the records they carry. Click **Attach ▸** on a row and pick a format to attach it to
every object of that kind at once.

![The Data Manager](../images/records-data-manager.png)

## Show a record field in a text

**Modify ▸ Link Text to Record…** makes a text show a field from another object's record.

1. Select a text and one other object (exactly two objects).
2. Choose **Modify ▸ Link Text to Record…**.
3. Pick the record and the field, then click **OK**.

The text then follows the field's value, so you can't type over it. Object Info shows
what it is **Linked To**; **Unlink** keeps the words and stops following the field. If
the text or the object is deleted, the link goes too.

### See which text is linked

**View ▸ Show ▸ Show Linked Text** colours every text that is filled in from data:

| Colour | The words come from |
|---|---|
| Blue | A record field |
| Green | A data tag's object |
| Purple | The drawing's or sheet's details, in a title block |
| Red | Nothing: the record, field or object isn't there |

The colours are on screen only, in Top/Plan and on sheets. They never print or export.
Text inside a viewport isn't coloured.

## Export and import record values

**Tools ▸ Database ▸ Export Records to CSV…** writes one row per object carrying a chosen
format: the object's Id, name and type, then one column per field.

**Tools ▸ Database ▸ Import Records from CSV…** reads such a file back. Each row's object
(matched by Id) gets the format, and the values of the columns named like its fields. Edit
the values in a spreadsheet between the two steps.

The instrument data exchange (**File ▸ Export ▸ Instrument Data (Excel, CSV)…** and
**File ▸ Import ▸ Instrument Data (CSV, Excel)…**) also carries every record attached to a lighting device, as `Record.Field` columns.

## Use records elsewhere

- **Worksheets**: a database row can list the objects carrying a format, and read fields as
  `'Rigging Hire'.'Day Rate'`. `RECORDFIELD("Record", "Field")` reads a field outside a
  database row. See [Worksheets](worksheets.md).
- **Record Report**: **Production ▸ Lighting Reports ▸ Place Report on Layer ▸ Record
  Report** places a table listing every object with a format: Object, Layer, Class, then
  one column per field. Choose the format from the **Record** pop-up in Object Info, and
  tick **Hide Empty Columns** to drop columns with no values. See
  [Paperwork](paperwork.md).
- **Data tags**: `#Rigging Hire.Asset No#` in a tag template shows the field. See
  [Data tags](data-tags.md).
- **Data Visualization** can colour objects by any record field. See
  [Data Visualization](data-visualization.md).
- **Label legends** can show a record field on lighting devices as `Record.Field`. See
  [Label legends](label-legends.md).
- **Tools ▸ Custom Selection…** selects by record field values, and
  **Production ▸ Find and Modify…** sets a record field on every object it finds. See
  [Selection](selection.md).

![Sheet LX-4 in the sample: the Rigging Hire Record Report beside the Rigging Costs worksheet](../images/worksheets-lx4.png)

## Plug-in parameters as records

A plug-in object's parameters read like a record named after its script. A plug-in called
Riser gives `'Riser'.'Width'` in worksheets and `#Riser.Width#` in data tags: the object's
own value, or the script's default. Objects imported as plug-ins from other programs read
their parameters the same way, under the plug-in's name. See [Scripts](scripts.md).

## Records in other files

- **DXF and DWG**: each object's records are exported as extended data under the
  application name VECTORCRAFT (`Format.Field=Value`). On import they come back as records,
  and any formats and fields the drawing lacks are made. See [DWG and DXF](dwg-dxf.md).
- **MVR**: the formats used (with their field types and defaults) and each object's values
  travel in VectorCraft's own data block. They are matched back by object when the file is
  read. See [GDTF and MVR](gdtf-mvr.md).
- **IFC**: each attached record is exported as a property set. See [IFC](ifc.md).
- **Other VectorCraft drawings**: formats come in with the objects and symbols that use
  them, matched by name and field name, when you paste or import from other files.

## Limits

- DWG files carrying records have not yet been checked in AutoCAD.
- Date fields read as text in worksheets, so you can't do date arithmetic on them there.
- Records on a symbol definition go only on new instances. Existing instances keep their
  own records.

## See also

- [Worksheets](worksheets.md)
- [Data tags](data-tags.md)
- [Resource Manager](resource-manager.md)
