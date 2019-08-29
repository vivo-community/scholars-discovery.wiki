**NOTE** assuming OpenVivo data has been imported into Solr index

# Person
```graphql
{
  # Mike Conlon's OpenVivo data graphql query:
  person(id: "orcid0000-0002-1304-8447") {
    id
    geographicLocation
    modTime
    name
    researchAreas {
      id
      label
    }
    positions {
      id
      label
      type
      organizations {
        label
      }
    }
    streetAddress
    phone
    websites {
      label
       url
    }
    geographicFocus {
      label
    }
    awardsAndHonors {
      id
    }
    educationAndTraining {
      id
      field
      abbreviation
      startDate
      endDate
      organization {
        label
      }
    }
    overview
    awardsAndHonors {
      label
      id
    }
    thumbnail
    image
    keywords
    primaryEmail
    additionalEmails
    scopusId
    preferredTitle
    selectedPublications {
      id
      title
      abstractText
      doi
      authorList
      authors {
        id
        label
      }
      publicationVenue {
        label
      }
      publisher {
        label
      }
      publicationDate
    }
    awardsAndHonors {
      label
    }
    clinicalActivities {
      label
    }
    publications {
      label
    }
  }
}
```

# Person Search

graphql```
query {
  personsFacetedSearch(
    facets: [{field: "keywords"},
      {field: "researchAreas"},
      {field: "selectedPublicationVenue"},
      {field: "selectedPublicationPublisher"},
      {field: "positions"}
    ],
    filters: [],
    paging: { pageSize:100, pageNumber: 0,
        sort:{ 
          orders: [{direction: ASC, property:"name"}]
        }  
    },
    query: "*",
  ) {
    content {
      id
      keywords
      name
      type
    }
    page {
      totalPages
      number
      size
      totalElements
    }
    facets {
      field
      entries {
        content { 
          value
          count 
        }
      }
    }
  }
}
```
