{
  entities: {
    users : {
      1 : {
        id: 1
        username: Shaquille Oatmeal
        previous_view_video_ids: [4]
      },
      2 : {
        id: 2
        username: Bread Pitt
        previous_view_video_ids: [4, 7]
      }
    },

    videos : {
      4 : {
        id: 4
        title: Space Jam
        video_url: www.youtube.com/spacejam
        description: "a breakfast that is out of this world"
        rating: 6.4
        director_name: Joe Pytka
        year: 1996
        show_name: null
      },
      7 : {
        id: 7
        title: Life in a Glass Oven
        video_url: www.youtube.com/bth
        description: "If you can't take the heat get out of the oven"
        rating: 7.6
        director_name: Mark Schwahn
        year: 2003 
        show_id: 9
      }
    },

    genres : {
      3 : {
        id: 3
        name: comedy
        video_ids: [4, 7]
      },
      8 : {
        id: 8
        name: drama
        video_ids: [4]
      }
    },
     show : {
      9 : {
        id: 9
        name: Bun Tree Hill
        video_ids: [4]
      }
   },
   ui: {
    loading: true/false
      },
    errors: {
      login: ["Incorrect username/password combination"],
      search: ["No trailers found including "*insert title/director/genre input*" "],
    },
    session: { currentUserId: 1 }
}