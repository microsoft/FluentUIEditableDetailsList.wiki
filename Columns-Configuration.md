DetailsList Columns are of type '**IColumn**'
Editable DetailsList Columns are of type **IColumnConfig**, a custom interface that extends **IColumn**

```
export interface IColumnConfig extends IColumn {
    key: string; // column key
    text: string; // column display text
    editable?: boolean; // are column fields editable?
    dataType?: string; // datatype for column values
    includeColumnInExport?: boolean; // include values of this column in export
    includeColumnInSearch?: boolean; // include values of this column in grid text search
    inputType?: EditControlType; // EditControlType value for the column. This can be TextField, Multiline TextField, DatePicker
    onChange?: any; // onChange Hook to trigger a callback when the value of the column changes
    maxLength?: number; // in case of TextField, the maximum no. of characters the column allows
};