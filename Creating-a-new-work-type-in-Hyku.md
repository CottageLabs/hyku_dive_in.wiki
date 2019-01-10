## To create a new work type, index and create views
### Generate a new work type
1. Generate a new work type
```
rails generate hyrax:work Dataset
```
### Create the model
2. Add fields to the work type model
    * Modify the model - app/models/dataset.rb
    ```
    property :alternate_id, predicate: ::RDF::Vocab::IANA.alternate, multiple: false do |index|
      index.as :stored_searchable
    end
    ```
### Index the fields defined in the model, so they can be searched
3. Add field to the indexer
    * You would need to add to the indexer, only if you haven't indexed in the model. We can skip this step. <br/>
      The [default set of descriptors for indexing](https://github.com/samvera/active_fedora/blob/master/lib/active_fedora/indexing/default_descriptors.rb) is described in active fedora
    * if you have defined a complex field, you would need to add an indexer for it

### Create a form for the model
4. Add fields to the work type form <br/>
    * Add the field to the list of terms in the form (app/forms/hyrax/dataset_form.rb)
        ```
        self.terms += [:resource_type, :alternate_id]
        ```
    * create a new edit field for it if you want it to be displayed as something other than a text field. The default is a text field. <br/>
    For example, to display a field as a url field <br>
        ```
        # app/views/records/edit_fields/_alternate_id.html.erb
        <div class="multi_value">
          <%= f.input :alternate_id,
            as: :url,
            required: f.object.required?(:alternate_id)
          %>
        </div>
        ```
    * Hyrax uses hydra-editor which uses simple forms<br/>
      https://github.com/samvera/hydra-editor<br/>
      https://github.com/plataformatec/simple_form<br/>
    * Input types available: <br/>
      https://github.com/plataformatec/simple_form#available-input-types-and-defaults-for-each-column-type
    * You could create a new input type if needed. This would be needed for nested fields. For example, I created an edit field for a field called _complex_person_, and I use the input type as _nested_person_ as I want the field to display multiple sub-fields
        ```
        # app/views/records/edit_fields/_complex_person.rb
        <div class="multi-nested">
          <%= f.input :complex_person,
            as: :nested_person,
            input_html: {
              class: '',
              data: {name: :complex_person}
            },
            required: f.object.required?(:complex_person)
          %>
          <button type="button" class="btn btn-link add">
            <span class="glyphicon glyphicon-plus"></span>
            <span class="controls-add-text">Add another person</span>
          </button>
        </div>
        ```
        I then create the input field for it at app/inputs/nested_person_input.rb. See [link](https://github.com/CottageLabs/willow/blob/master/willow/app/inputs/person_statement_input.rb) for the code example. In our case this file would need to be named nested_person_input.rb and the class name NestedPersonInput <br/><br/>
        This file inherits from [nested_attributes_input.rb](https://github.com/CottageLabs/willow/blob/master/willow/app/inputs/nested_attributes_input.rb) where we have methods to build the field, add a row, generate the appropriate id and name for each new row and to be able to delete them all if needed. <br/><br/>
        You also would need the JavaScript that handles adding of nested fields and destroying them, which uses the classes and data attributes used when building the field. See [manage_repeating_nested_fields.js](https://github.com/CottageLabs/willow/blob/master/willow/app/assets/javascripts/manage_repeating_nested_fields.js) and [nested_field_manager.js](https://github.com/CottageLabs/willow/blob/master/willow/app/assets/javascripts/nested_field_manager.js)

### Work on the views for the model
5. Add the fields to the catalog controller so it appears on the search page
    * Catalog controller - app/controllers/catalog_controller <br/>
      Here you can add the field to the list of indexed fields, show fields and search fields
      ```
      config.add_index_field solr_name("alternate_id", :stored_searchable), label: "Alternate ID"
      config.add_show_field solr_name('alternate_id', :stored_searchable)
      config.add_search_field('alternate_id') do |field|
        solr_name = solr_name("alternate_id", :stored_searchable)
        field.solr_local_parameters = {
          qf: solr_name,
          pf: solr_name
        }
      end
      ```
      We have only indexed and stored the field in the model. So we will not be adding to the list of faceted fields in the catalog controller.

5. Add the detailed view page for the model<br/>
    You would need to modify the following
    * solr_document - app/models/solr_document.rb
      ```
      def alternate_id
        self[Solrizer.solr_name('alternate_id', :stored_searchable)]
      end
      ```
    * presenter - app/presenters/hyrax/dataset_presenter.rb
      ```
      delegate :alternate_id, to: :solr_document
      ```
    * attribute_row <br/>
      app/views/hyrax/dataset/_attribute_rows.html.erb copied from app/views/hyrax/base/_attribute_rows.html.erb <br/>
      I copy it as I have different fields in each of my models, or the order of the fields changes, but I guess you could just edit the one in the base <br/>
      ```
      <%= presenter.attribute_to_html(:alternate_id) %>
      ```
    * The presenter uses a renderer which has the html code to display for the field. The default rendered is a text field in a list. If you would like it to be displayed differently, Hyrax has defined the following [renderers](https://github.com/samvera/hyrax/tree/master/app/renderers/hyrax/renderers). 
      * date
      * external_link
      * faceted (which will provide a link to do a faceted search) <br/><br/>
   * You would need to define your own renderer for a complex field

## questions
 * How to display a multi-valued field in the edit form? The default seems to be for a single valued field
 * Displaying facets in search - id versus term

## Next steps
 * Generate the Datacite dataset work type
    https://schema.datacite.org/meta/kernel-4.1/doc/DataCite-MetadataKernel_v4.1.pdf <br/>
    See this implemented in [Willow](https://github.com/CottageLabs/willow/tree/master/willow) (a Hyrax project)
      * Model - https://github.com/CottageLabs/willow/blob/master/willow/app/models/dataset.rb
        The model refers to a few nested fields (a field containing a list of sub fields), with classes defined for each of them in https://github.com/CottageLabs/willow/tree/master/willow/app/models/concerns
      * Edit -
      * View - https://github.com/CottageLabs/willow/tree/master/willow/app/views/hyrax/datasets. This uses custom renderers defined in https://github.com/CottageLabs/willow/tree/master/willow/app/renderers
      * Javascript - 