## Below are the known issues to resolve when upgrading

* Update package.json dependencies
* Change all md-list-icon to mdListIcon
* Change all md-list-avatar to mdListAvatar
* Change all md-line to mdLine
* Change all md-list-avatar to mdListAvatar
* Change all md-button, md-raised-button, md-fab to mat-button, mat-raised-button & mat-fab
* Change all md-input-container to md-form-field
* Hamburger menu button must be manually added to td-layout-nav
* In md-toolbar change `(click)="!media.query('gt-xs') && manageList.close()"` to `[tdLayoutManageListClose]="!media.query('gt-xs')"`
* Paging Bar 
  * Manually add md-select "Per Page"
  * Remove [pageSizes], [pageSizeAll], [pageSizeAllText] inputs
