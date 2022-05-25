* Contact: [Roar Brænden](https://github.com/roarbra)
* Tracker: 
* TLDR: HTTPResponse handling error responses
* Branch: 

# Description

At the moment the HTTPClient / HTTPResponse have no good way of handling error responses from the server. They will turn up as an exception at the client.get() or client.post() calls.

My suggestion is to avoid this exception and add two methods to HTTPResponse:

- boolean isOK()

- InputStream getErrorStream() throws IOException

The isOK method should return true on http statusCode = 200 when the URLConnection is a HTTP connection. In case it is a FileUrlConnection it should return if the file exists.

The method getErrorStream() is for gt-http plugins that can handle an error response. The SimpleHTTPResponse would just get an exception if it tries to open a connection when the statusCode is 4xx or 5xx. Same goes for FileUrlConnection.

The method getResponseStream() should throw an exception in cases isOK would return false. The message should inform of the possibility to get the content of the error by calling getErrorResponse().

References:

* [Issue that might have use of this change](https://osgeo-org.atlassian.net/browse/GEOT-7092)
* [Issue that are suggesting something similar](https://osgeo-org.atlassian.net/browse/GEOT-7067)

# Status

Choose one of:

* [x] Under Discussion
* [ ] In Progress
* [ ] Completed
* [ ] Rejected,
* [ ] Deferred

Voting:

* Andrea Aime:
* Ian Turton:
* Jody Garnett:
* Nuno Oliveira:
* Simone Giannecchini:
* Torben Barsballe:

# Tasks

1. Update implementation
2. Verify with test case
3. Remove deprecated code
4. Documentation changes
   * API change make a note [upgrading page](http://docs.geotools.org/latest/userguide/welcome/upgrade.html).
   * Update the user guide with code example

# Example where we would parse a ServiceException

Before:

        if (httpResponse.getContentType().toLowerCase().equals("application/vnd.ogc.se_xml")) {
            try {
                throw parseException(httpResponse.getResponseStream()); // Throws exception if status code something else than 200.
            } finally {
                httpResponse.dispose();
            }
        }

After:

        if (!httpResponse.isOK()) {
            try {
                if (httpResponse.getContentType().toLowerCase().equals("application/vnd.ogc.se_xml")) {
                     throw parseException(httpResponse.getErrorStream());
                } else {
                     throw new IOException("Server returned error on request.");
                }
            } finally {
                httpResponse.dispose();
            }
        }

# Example where we can't handle the error response.

Before:

    HTTPResponse httpResponse = httpClient.get(tile.getUrl(), headers);
            try {
                return ImageIOExt.readBufferedImage(httpResponse.getResponseStream());
            } finally {
                httpResponse.dispose();
            }

After:

    HTTPResponse httpResponse = httpClient.get(tile.getUrl(), headers);
            try {
                if (httpResponse.isOK()) {
                     return ImageIOExt.readBufferedImage(httpResponse.getResponseStream());
                } else {
                     throw new IOException("Couldn't get image of tile: " + tile.getId());
                }
            } finally {
                httpResponse.dispose();
            }