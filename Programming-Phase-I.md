It has been 2 weeks since the coding phase has started and our focus is mainly on the upgradation of Server APIs. The first challenge was to implement the authentication mechanism in order to make the API more secure. After doing some research and some discussion with my mentor, Lionel, we will be finally implementing token-based authentication. More details can be found on the [blog](http://thejackalofjavascript.com/architecting-a-restful-node-js-app/)).

There was a major upgrade in the way unit test cases were defined. Earlier, we used to call the routes internally using the fake response to validate the backend logic. But now we are following a much flexible method to test API using Mocha and Chai. Chai is an assertion library for node and it helps us write test cases in beautiful and more realistic manner. Following are some code snippets just to point out the difference it has made.


        // BEFORE
        var res = {send: function(value) {
          this.value = value;
        }};

        activities.findAll({params: {},query: {}}, res);

        // Start test
        describe('#findAll()', function() {

          it('should return all activities', function() {
            assert.equal(28, res.value.length);
          });

          it('should return all fields', function() {
            for (var i = 0 ; i < res.value.length ; i++) {
              var item = res.value[i];
              assert.notEqual(item.id, undefined);
              assert.notEqual(item.name, undefined);
              assert.notEqual(item.version, undefined);
              assert.notEqual(item.directory, undefined);
              assert.notEqual(item.favorite, undefined);
              assert.equal(item.activityId, null);
              assert.notEqual(item.index, undefined);
            }
          });  
        });

        // AFTER
        it('it should return all fields', (done) => {
          chai.request(server)
            .get('/api/v1/activities')
            .set('x-access-token', fakeUser.token)
            .set('x-key', fakeUser.user.name)
            .end((err, res) => {
              res.should.have.status(200);
              for (var i = 0; i < res.body.length; i++) {

                res.body[i].should.be.a('object');
                res.body[i].should.have.property('id').not.eql(undefined);
                res.body[i].should.have.property('name').not.eql(undefined);
                res.body[i].should.have.property('version').not.eql(undefined);
                res.body[i].should.have.property('directory').not.eql(undefined);
                res.body[i].should.have.property('favorite').not.eql(undefined);
                res.body[i].should.have.property('activityId').eql(null);
                res.body[i].should.have.property('index').not.eql(undefined);
              }
              done();
            });
        });

 
 

write about pagination



write about next steps