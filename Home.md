  if (my.parser == TRUE && this->parts != NULL) {
      int   i;
      int   len = (int)array_length(this->parts);
      URL   u;
      ARRAY arr = new_array();
      void  *status   = NULL;
      CREW  C = new_crew(3, len, FALSE);
      for (i = 0; i < len; i++) {
        BROWSER b = new_browser(i);
        u = (URL)array_get(this->parts, i);
        browser_set_uri(b, u);
        array_npush(arr, b, BROWSERSIZE);
        if (url_get_scheme(u) == UNSUPPORTED) {
          ;;
        } else if (my.cache && is_cached(this->conn->cache, u)) {
          RESPONSE r = new_response();
          response_set_code(r, "HTTP/1.1 200 OK");
          response_set_from_cache(r, TRUE);
          __display_result(this, r, u, 0, 0.00);
          r = response_destroy(r);
          ;;
        } else {
          this->auth.bids.www = 0;
          // We'll only request files on the same host as the page
          if (! __no_follow(url_get_hostname(u))) {
            crew_add(C, (void*)__single_request, b);
          }
        }
      } crew_join(C, TRUE, &status);
    }
