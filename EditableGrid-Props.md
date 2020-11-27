EditableGrid Props inherit from the IDetailsListProps. This means that the Editable Grid can be configured to be used a normal DetailsList too. 
Below are the new properties introduced the the Editable Grid wrapper.
```
export interface Props extends IDetailsListProps {
    items: any[]; // grid data
    columns: IColumnConfig[]; // grid columns
    enableExport?: boolean; // true => enable export, false => disable export
    exportFileName?: string; // export file name. This is applicable only if enableExport = true
    enableSave?: boolean;
    enableRowEdit?: boolean;
    enableColumnEdit?: boolean;
    enableBulkEdit?: boolean;
    enableCellEdit?: boolean;
    onGridSelectionChange?: any;
    onGridUpdate?:any;
    onGridSave?:any
    enableGridRowsDelete? : boolean;
    enableGridRowsAdd?: boolean;
    enableTextFieldEditMode?: boolean;
    enablePagination?: boolean;
    pageSize?: number;
    onExcelExport?: any;
    height?: string;
    width? : string;
    position?: string;
    enableUnsavedEditIndicator?: boolean;
}
```