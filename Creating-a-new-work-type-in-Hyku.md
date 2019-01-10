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
    * The field could also point to another class, if you want a field to be made of a number of sub fields. I call this complex / nested fields. lets add a person field as an example
       ```
       property :complex_person, predicate: ::RDF::Vocab::SIOC.has_creator, class_name:"ComplexPerson"
       ```
       You would need to tell rails to accept this property as a nested property. Add the following line to your model. <br>
       _Note_: If you are including hyrax basic metadata, this line should be placed after that.
       ```
       accepts_nested_attributes_for :complex_person, reject_if: :person_blank, allow_destroy: true
       ```
       The above statement has validation - reject_if :person_blank which can be defined in app/models/concerns. <br/><br/>
       ```
       # app/models/concerns/complex_validation.rb
       module ComplexValidation
         extend ActiveSupport::Concern
         included do
           # person_blank
           #   Requires first name or last name or name
           resource_class.send(:define_method, :person_blank) do |attributes|
             (Array(attributes[:first_name]).all?(&:blank?) &&
             Array(attributes[:last_name]).all?(&:blank?) &&
             Array(attributes[:name]).all?(&:blank?))
           end
         end
       end
       ```
       Include this module in the dataset model
       ```
        include ComplexValidation
       ```
       We would need to define the class ComplexPerson. I usually add these as a model concern in app/models/concerns/complex_person.rb
       ```
       class ComplexPerson < ActiveTriples::Resource
          configure type: ::RDF::Vocab::FOAF.Person
          property :first_name, predicate: ::RDF::Vocab::FOAF.givenName
          property :last_name, predicate: ::RDF::Vocab::FOAF.familyName
          property :name, predicate: ::RDF::Vocab::VCARD.hasName
          property :role, predicate: ::RDF::Vocab::MODS.roleRelationship
          property :affiliation, predicate: ::RDF::Vocab::VMD.affiliation
          property :complex_identifier, predicate: ::RDF::Vocab::MODS.identifierGroup,
                    class_name:"ComplexIdentifier"
          accepts_nested_attributes_for :complex_identifier
          property :uri, predicate: ::RDF::Vocab::Identifiers.uri


          ## Necessary to get AT to create hash URIs.
          def initialize(uri, parent)
            if uri.try(:node?)
              uri = RDF::URI("#person#{uri.to_s.gsub('_:', '')}")
            elsif uri.start_with?("#")
              uri = RDF::URI(uri)
            end
            super
          end

          def final_parent
            parent
          end

          def persisted?
            !new_record?
          end

          def new_record?
            id.start_with?('#')
          end
       end
       ```
       You may need to add an override to fix a Hyrax error encountered with creating and destroying nested objects with a blank node. Create a file in [config/initializers/work_form_override.rb](https://github.com/CottageLabs/willow/blob/master/willow/config/initializers/work_form_override.rb)

### Index the fields defined in the model, so they can be searched
3. Add field to the indexer
    * You have the option of either adding the logic for indexing in the model or in the indexer. In the above code snippet we have it included in the model.
      The [default set of descriptors for indexing](https://github.com/samvera/active_fedora/blob/master/lib/active_fedora/indexing/default_descriptors.rb) is described in active fedora
    * if you have defined a complex field, you would need to add an indexer for it
        ```
        # app/indexers/complex_field/person_indexer.rb
        module ComplexField
          module PersonIndexer
            def generate_solr_document
              super.tap do |solr_doc|
                index_person(solr_doc)
              end
            end

            def index_person(solr_doc)
              creators = object.complex_person.map { |c| (c.first_name + c.last_name).reject(&:blank?).join(' ') }
              creators << object.complex_person.map { |c| c.name.reject(&:blank?) }
              creators = creators.flatten.uniq.reject(&:blank?)
              solr_doc[Solrizer.solr_name('complex_person', :stored_searchable)] = creators
              solr_doc[Solrizer.solr_name('complex_person', :facetable)] = creators
              solr_doc[Solrizer.solr_name('complex_person', :displayable)] = object.complex_person.to_json
              object.complex_person.each do |c|
                person_name = c.name.reject(&:blank?)
                unless c.role.blank?
                  # index against the role. For example: complex_person_author
                  label = c.role.first
                  fld_name = Solrizer.solr_name("complex_person_#{label.downcase.tr(' ', '_')}", :stored_searchable)
                  solr_doc[fld_name] = [] unless solr_doc.include?(fld_name)
                  solr_doc[fld_name] << person_name
                  solr_doc[fld_name].flatten!

                  fld_name = Solrizer.solr_name("complex_person_#{label.downcase.tr(' ', '_')}", :facetable)
                  solr_doc[fld_name] = [] unless solr_doc.include?(fld_name)
                  solr_doc[fld_name] << person_name
                  solr_doc[fld_name].flatten!
                end
              end
            end
          end
        end
       ```
       Include the indexer in the dataset indexer 
       ```
       #app/models/indexers/dataset_indexer.rb
        class DatasetIndexer < Hyrax::WorkIndexer
          # This indexes the default metadata. You can remove it if you want to
          # provide your own metadata and indexing.
          include Hyrax::IndexesBasicMetadata

          # Fetch remote labels for based_near. You can remove this if you don't want
          # this behavior
          include Hyrax::IndexesLinkedMetadata

          # Custom indexers for dataset model
          include ComplexField::PersonIndexer
        end
        ```
### Create a form for the model
4. Add fields to the work type form <br/>
    * Add the field to the list of terms in the form (app/forms/hyrax/dataset_form.rb)
        ```
        self.terms += [:resource_type, :alternate_id, :complex_person]
        ```
    * Include all the nested params for complex_person in the permitted_attributes
        ```
        def self.permitted_person_params
          [:id,
           :_destroy,
           {
             name: [],
             role: [],
             affiliation: [],
             complex_identifier_attributes: permitted_identifier_params,
             uri: []
           }
          ]
        end

        def self.build_permitted_params
          permitted = super
          permitted << { complex_person_attributes: permitted_person_params }
        end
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
        In addition to rendering the form, you need the JavaScript that handles adding of nested fields and destroying them in the form, which uses the classes and data attributes used when building the field. See [manage_repeating_nested_fields.js](https://github.com/CottageLabs/willow/blob/master/willow/app/assets/javascripts/manage_repeating_nested_fields.js) and [nested_field_manager.js](https://github.com/CottageLabs/willow/blob/master/willow/app/assets/javascripts/nested_field_manager.js)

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
      <%= presenter.attribute_to_html(:complex_person, render_as: :nested_person, label: t('hyrax.fields.complex_person'), html_dl: true) %>
      ```
    * The presenter uses a renderer which has the html code to display for the field. The default rendered is a text field in a list. If you would like it to be displayed differently, Hyrax has defined the following [renderers](https://github.com/samvera/hyrax/tree/master/app/renderers/hyrax/renderers). 
      * date
      * external_link
      * faceted (which will provide a link to do a faceted search)
      * linked_data <br/><br/>
   * You would need to define your own renderer for the complex_person field. I have called this nested_person abover
        ```
        # app/renderers/nested_person_attribute_renderer.rb
        class NestedPersonAttributeRenderer < Hyrax::Renderers::FacetedAttributeRenderer
          private
          def li_value(value)
            value = JSON.parse(value)
            html = []
            value.each do |v|
              person = []
              unless v.dig('name').blank?
                label = "Name"
                val = link_to(ERB::Util.h(v['name'][0]), search_path(v['name'][0]))
                person << [label, val]
              else
                creator_name = []
                unless v.dig('first_name').blank?
                  creator_name = v['first_name']
                end
                unless v.dig('last_name').blank?
                  creator_name += v['last_name']
                end
                creator_name = creator_name.join(' ').strip
                label = "Name"
                val = link_to(ERB::Util.h(creator_name), search_path(creator_name))
                person << [label, val]
              end
              unless v.dig('affiliation').blank?
                label = 'Affiliation'
                val = v['affiliation'][0]
                person << [label, val]
              end
              unless v.dig('role').blank?
                label = 'Role'
                val = v['role'][0]
                term = RoleService.new.find_by_id(val)
                val = term['label'] if term.any?
                person << [label, val]
              end
              html << person if person.any?
            end
            html_out = ''
            unless html.blank?
              html_out = '<table class="table nested-table"><tbody>'
              html.each do |person|
                person.each_with_index do |h,index|
                  if (index + 1) == person.size
                    html_out += '<tr class="end">'
                  else
                    html_out += '<tr>'
                  end
                  html_out += "<th>#{h[0]}</th><td>#{h[1]}</td></tr>"
                end
              end
              html_out += '</tbody></table>'
            end
            %(#{html_out})
          end
        end        
        ```

## questions
 * How to display a multi-valued field in the edit form? The default seems to be for a single valued field
 * Displaying facets in search - id versus term

## Next steps
 * Generate the Datacite dataset work type
    https://schema.datacite.org/meta/kernel-4.1/doc/DataCite-MetadataKernel_v4.1.pdf <br/>
    See this implemented in [Willow](https://github.com/CottageLabs/willow/tree/master/willow) (a Hyrax project)
      * Model - https://github.com/CottageLabs/willow/blob/master/willow/app/models/dataset.rb
      * Edit - https://github.com/CottageLabs/willow/blob/master/willow/app/forms/hyrax/dataset_form.rb
      * View - https://github.com/CottageLabs/willow/tree/master/willow/app/views/hyrax/datasets. This uses custom renderers defined in https://github.com/CottageLabs/willow/tree/master/willow/app/renderers
      * Javascript - 