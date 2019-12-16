# Migrating td-expansion-panel to mat-expansion panel
  
Migrating to mat-expansion panel starts with using the `mat-expansion-panel` tag. 

To see inputs outputs and methods for `mat-expansion-panel` visit: [https://material.angular.io/components/expansion/api](https://material.angular.io/components/expansion/api)

## Label and sub-label differences
* `<mat-expansion-panel>` breaks down label and sub label into its own custom tags that live as children of `mat-expansion-panel-header`
	* For label use: `mat-panel-title`
	* For sublabel use: `mat-panel-description`

**Example Usage**
Before
```
<td-expansion-panel 
	label="Expansion Name" 
	sublabel="Expansion Description">
	Content goes here
</td-expansion-panel>
```
After
```
<mat-expansion-panel>
    <mat-expansion-panel-header>
      <mat-panel-title>
	      Expansion Name
      </mat-panel-title>
      <mat-panel-description>
        Expansion Description
      </mat-panel-description>
    </mat-expansion-panel-header>
    Content goes here
</mat-expansion-panel>
```

## Resources
To learn more about mat-expansion-panel visit the [Angular Material Docs](https://material.angular.io/components/expansion/overview) site.