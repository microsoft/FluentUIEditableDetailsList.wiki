DetailsList Columns are of type '**IColumn**'
Editable DetailsList Columns are of type **IColumnConfig**, a custom interface that extends **IColumn**

```
export interface IColumnConfig extends IColumn {
    key: string; // column _key_
    text: string; // _column display text_
    editable?: boolean; // _are column fields editable?_
    dataType?: string; // _datatype for column values_
    includeColumnInExport?: boolean; // _include values of this column in export_
    includeColumnInSearch?: boolean; // _include values of this column in grid text search_
    inputType?: EditControlType; // _EditControlType value for the column. This can be TextField, Multiline TextField, DatePicker_
    onChange?: any; // _onChange Hook to trigger a callback when the value of the column changes_
    maxLength?: number; // _in case of TextField, the maximum no. of characters the column allows_
};